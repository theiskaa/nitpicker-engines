# Nitpicker engines

The programs Nitpicker uses to run local AI models on a Mac with Apple silicon. They aren't part of the app: it fetches one from [the release here](https://github.com/theiskaa/nitpicker-engines/releases/tag/engines) the first time a local model needs it, and only takes a file whose size and SHA-256 match what the app was built with.

There is nothing here to install by hand.

| File | What it is |
| --- | --- |
| `gguf-….tar.xz` | `llama-server` and its libraries from [llama.cpp](https://github.com/ggml-org/llama.cpp) b13702, as its makers build them, without the names only a debugger needs |
| `mlx-….tar.xz` | A small program around [mlx-swift](https://github.com/ml-explore/mlx-swift) 0.33.1 and [mlx-swift-lm](https://github.com/ml-explore/mlx-swift-lm) 3.33.0 |

Both are signed with a Developer ID certificate. They belong to their authors and are under their own licences, which are in the `Licenses` folder of each file.

Older files stay here, as older versions of the app still ask for them.
