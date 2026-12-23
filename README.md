# Jonathan Rahn

Hands-on machine learning since 2015. In my own time I have reimplemented papers, trained small transformers from scratch and worked on computer vision and reinforcement learning. Lately it is post-training and inference on hardware I own.

[Site](https://jorahn.github.io/) · [Writing](https://jorahn.github.io/writing/) · [Hugging Face](https://huggingface.co/jrahn) · [LinkedIn](https://www.linkedin.com/in/jonrahn/)

## CPU inference for a 180B model (2026)

Qwen3.8-Flash-Next (about 180B parameters, 6B active, 4-bit) on two 2016 Dell R530s, without a GPU: 33 tokens per second on one stream.

- Each expert is pinned to the memory of one CPU socket. Activations move, weights don't.
- The two machines exchange activations over RDMA; the model's multi-token-prediction head drives speculative decoding.
- Coding agents wrote the C++ engine in an autoresearch loop: every experiment pre-registered, checked bit-exact against a reference, and kept only if it beat the noise floor.

[Essay with measurements](https://jorahn.github.io/writing/own-your-intelligence/)

## Post-training for CAD code (2026)

Qwen4-35B-A3B learns to write CadQuery programs, scored on whether the geometry matches the reference within a small tolerance. On held-out items: 14.2% for the base model, 66.7% after a short supervised run and RL, 54.6% after distillation.

## ROOK and RookWorld (2024–25)

One 124M GPT-2 that plays chess and simulates the board, trained with llm.c on Stockfish annotations written out as text. The prompt prefix selects the task: a move, or the next state, reward and termination. Open research at LAION with Qi Sun and Jenia Jitsev. GRPO on top in 2025 did not clearly improve on the starting model.

[Research note](https://laion.ai/notes/rook/) · [results](https://jorahn.github.io/projects/rook/) · code: [RookWorld](https://github.com/jorahn/RookWorld), [rook](https://github.com/jorahn/rook), [GRPO with TRL](https://github.com/jorahn/rookworld-trl), [GRPO in PyTorch](https://github.com/jorahn/rookworld-rlvr) · [models](https://huggingface.co/jrahn) · data: [rook-40m](https://huggingface.co/datasets/lfsm/rook-40m), [rookworld_7m](https://huggingface.co/datasets/jrahn/rookworld_7m) · [browser demo](https://jorahn.github.io/research/rook-clf-demo/)

## Earlier

- **Small language models** (2024): a 350M model pre-trained with llm.c on FineWeb-Edu, with OpenHermes instructions mixed in, and fine-tunes of Llama 3 8B. [350M model](https://huggingface.co/jrahn/gpt2_350M_edu_hermes) · [instruction-tuning code](https://github.com/jorahn/hf_sft_openhermes) · [Llama 3 fine-tune](https://huggingface.co/jrahn/llama-3-8b-claudstruct-v3)
- **Chess data and encoders** (2020–23): [chess-to-text](https://github.com/jorahn/chess-to-text) for LAION's strategic game dataset, and YoloChess, a DeBERTa move predictor ([model](https://huggingface.co/jrahn/yolochess_mlm_azure-cloud-35))
- **Vision and regression** (2021): posts on [CLIP on a Raspberry Pi](https://jorahn.github.io/writing/embedded-ai/), [fine-tuning vision models with timm](https://jorahn.github.io/writing/pytorch-timm-vision/) and [imbalanced regression](https://jorahn.github.io/writing/imbalanced-regression/)
- **Wide & Deep in Keras** (2017): a [reimplementation](https://github.com/jorahn/keras-wide-n-deep) of Google's network
