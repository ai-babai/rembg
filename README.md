# Open BEN3 and BiRefNet-general in rembg

[Six-second comparison video](comparison.mp4) · [Full measurements](measurements.json) · [Integration commit](https://github.com/ai-babai/rembg/commit/dc6bdd694026d40df2154060c7f05f393f716334)

![Five equally spaced sample frames per scene, showing source, BEN3 and BiRefNet-general over blue](comparison.jpg)

Each model processed all three clips through FFmpeg and `rembg b`. Each clip has 24 different frames at 640 × 360 and 12 fps. Both models produced one correctly sized alpha mask per frame. The PNG stream has no timestamps. The comparison uses the input frame rate.

| RTX A5000, batch 1 | BEN3 | BiRefNet-general |
| --- | ---: | ---: |
| Warm median per frame | 196 ms | 414 ms |
| Warm p95 per frame | 211 ms | 439 ms |
| Peak device memory sampled every 100 ms | 7,415 MiB | 15,615 MiB |
| Peak process RSS | 1,513 MiB | 2,041 MiB |

ONNX Runtime 1.23.2 CUDA, Python 3.12.3, `OMP_NUM_THREADS=2`, default provider settings. Times cover the in-memory `remove(..., only_mask=True)` call, including image preparation and returning the mask to the host. Each model ran in a fresh process for each clip. The GPU measurements used [the inference commit](https://github.com/ai-babai/rembg/commit/be22fc7ef4127267eb3e30b1df7f9e2c7b8eff54). The follow-up changes OpenCV and cache handling at session construction. Warm times use frames 2–24 from each clip (69 samples). Peak memory includes the first frame. Encoding, downloading and model loading are outside the timing interval.

The cat illustrates a trade-off: BEN3 retains the rim of the bed with the animal, while BiRefNet drops more of the bed and leaves a detached piece in some frames. On the jellyfish, BiRefNet carries more dark background into the composite along the tentacles. The yellow wings look similar on both; BEN3 drops thin antennae on frames 000–001. These clips have no ground-truth alpha. The JSON includes a temporal proxy: the mean absolute frame-to-frame change in alpha on the union of both models’ edges, restricted to 5 × 5 neighborhoods where RGB changes by at most 8/255. A consistently wrong mask can also score well. Both model runs used the same Linux FFmpeg 6.1.1 decoder. The display panels and stable-RGB metric use a macOS FFmpeg 8.1 decode of the same clips; their RGB bytes differ across builds.

## Repeat the frame comparison

Install the integration branch with the extras for your backend (use `cpu` for CPU inference).

```sh
pip install 'rembg[gpu,cli,ben3] @ git+https://github.com/ai-babai/rembg.git@dc6bdd694026d40df2154060c7f05f393f716334'
rembg d ben3 birefnet-general
```

[Clip sources and exact commands](clips.json) include source hashes, time intervals and FFmpeg options. With a prepared input clip:

```sh
for model in ben3 birefnet-general; do
  ffmpeg -loglevel error -i cat.mp4 -f rawvideo -pix_fmt rgb24 - |
    rembg b -m "$model" -om -o "$model/%03d.png" 640 360
done
```

## Model provenance and numerical checks

[Prama LLC’s open BEN3 generator](https://github.com/PramaLLC/BEN3/tree/852e1a702beec9ab1d2fed2f09c9e36899f14c4e) by Maxwell Meyer and Jack Spruyt uses Meta’s DINOv3 encoder. Tested the [public PyTorch checkpoint](https://huggingface.co/PramaLLC/BEN3/tree/7b3e49e2b12e5ea3fc18ca52a410dc9fe3e9f538) (SHA-256 `9cdac727cb8df75158fc996af8c311b5f61590e638710b6b8af3c6eee4f90e97`) against [Crealika’s FP32 ONNX](https://huggingface.co/Crealika/BEN3-ONNX/tree/39eec8b229faabf547c4952993288dcf81dc3309) (434,057,333 bytes, SHA-256 `798ff57f5cd8eef08eb8475f663369644ace44af14e2f3f261146e2322379af2`). Prama states MIT subject to third-party terms. The adapter downloads the [full DINOv3 License](https://github.com/facebookresearch/dinov3/blob/6876159a11b4df116f30f667f8c9888617df0751/LICENSE.md) alongside the ONNX.

For the first frame of each clip and the rembg car fixture, the reference and export received the same normalized RGB input. With TF32 disabled on both sides, the largest absolute difference in alpha was 0.000076, and no pixels crossed the 0.5 threshold. With default CUDA settings the restored 8-bit masks differed by at most 4/255. The speed and quality comparisons above use the defaults.

## Credits and media license

The comparison video and image are available under [CC BY-SA 4.0](https://creativecommons.org/licenses/by-sa/4.0/). The originals were trimmed, resized and resampled; model masks were composited over blue and the panels labeled. The butterfly clip retains the author's slow motion.

- [Housecat Grooming Itself](https://commons.wikimedia.org/w/index.php?title=File:Housecat_Grooming_Itself.webm&oldid=1303934040), Thebombzen, [CC BY-SA 4.0](https://creativecommons.org/licenses/by-sa/4.0/).
- [Brown jellyfish – Tokyosealifepark](https://commons.wikimedia.org/w/index.php?title=File:Brown_jellyfish_-_Tokyosealifepark_-_2019_1_8.webm&oldid=1099431550), Nesnad, [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/).
- [Eurema mandarina flying ×40](https://commons.wikimedia.org/w/index.php?title=File:Eurema_mandarina_flying_x40_SlowMotion1.webm&oldid=1246692844), Phonon.b, [CC BY-SA 4.0](https://creativecommons.org/licenses/by-sa/4.0/).
