# Five months of Immich ML on the wrong execution provider

Broken April 13 to September 19, 2026.

## Symptom

There wasn't one, from outside. Immich's ML service answered `/ping` with 200
the whole time. Face detection and smart search just never produced anything
new. When I finally read the ML log there were 615 `Worker was sent SIGSEGV!`
entries, one for every model load over five months.

## Cause

The Python environment had `onnxruntime-openvino` installed, so ONNX Runtime
picked `OpenVINOExecutionProvider`, which is Intel's, on a machine whose only
GPU is NVIDIA. Every model load crashed the worker.

## Fix

Getting CUDA working on a Pascal card (GTX 1050 Ti) in 2026 meant finding the
last version of everything that still supports it:

- `onnxruntime-gpu` with the CUDA 12 runtime wheels. CUDA 13 dropped Pascal.
- `nvidia-cudnn-cu12` pinned to 9.10.2. cuDNN 9.11 dropped everything older
  than Turing. Newer versions install and load fine, then fail on the first
  convolution with `no kernel image is available for execution on the device`.
- A systemd drop-in that sets `LD_LIBRARY_PATH` to the pip-installed NVIDIA
  libraries. Without it, ONNX Runtime can't find `libcublasLt.so.12` and
  silently falls back to CPU. It logs the problem but keeps serving requests.

Result: about 24 ms per face detection on the GPU.

## Keeping it fixed

Every Immich update undid this. The update helper rebuilds the environment with
`uv sync --extra openvino` (or `--extra cpu`), and `uv sync` removes anything
it didn't lock.

So I wrote `immich-ml-cuda.sh`, which:

1. removes the marker that makes the helper choose OpenVINO,
2. runs `uv sync --extra cuda --frozen`, using the CUDA extra that Immich's own
   project file has and the helper never uses,
3. installs the pinned CUDA 12 and cuDNN libraries,
4. rebuilds the library-path drop-in from the real install paths,
5. restarts the service and runs one real CLIP inference, requiring
   `CUDAExecutionProvider` in the new log lines.

The app updater runs it after every Immich update and rolls back if it fails.
A twice-daily check runs it in `--check` mode with a heartbeat monitor, so a
silent fallback to CPU between updates also pages me.

I tested it by breaking it on purpose: I ran the helper's exact `uv sync
--extra openvino`, confirmed `--check` failed, and confirmed the repair
restored CUDA in about 2 minutes.

## Runway

Immich's current CUDA extra pins ONNX Runtime 1.27, which still has a CUDA 12
build. When Immich moves past that, the plan is to hold 1.27.1. The hard limit
is NVIDIA's end of Pascal security updates in October 2028.
