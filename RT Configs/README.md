# RT Configs

Configs no longer done due to being similar to default settings

```
; If you want to keep RT High Reflections but use RT Medium/Low GI/Shadows, put these under ``[SystemSettings]`` in Engine.ini
r.Lumen.Reflections.DownsampleFactor=1
r.Lumen.Reflections.WaterDownsampleFactor=1
r.Lumen.TranslucencyReflections.FrontLayer.Allow=1
r.Lumen.TranslucencyReflections.FrontLayer.DownsampleFactor=1
r.Water.SingleLayer.Reflection.DownsampleCheckerboard=0
; Helps performance if CPU bottlenecked when using RT
r.RayTracing.Geometry.InstancedStaticMeshes.Culling=1
```

---

To disable denoiser and default TAA for reflection to use with DLSS Preset L or M (see [Digital Foundry video](https://youtu.be/Lv8tJoiApd8?t=386) for reason and examples)

Only works well with RT High, not good enough to denoise RT Low or Medium

Add these commands under ``[SystemSettings]`` in Engine.ini
```
; Don't use this when playing in New Federation, Lumen reflection is forced to half res and DLSS can't denoise it properly
r.Reflections.Denoiser=0
r.Water.SingleLayer.SSRTAA=0
r.Lumen.Reflections.BilateralFilter=0
r.Lumen.Reflections.Temporal=0
r.Lumen.Reflections.ScreenSpaceReconstruction=0
```

---

To use NVIDIA Ray Reconstruction (Demanding but you can try)
- Add ``r.NGX.DLSS.DenoiserMode=1`` and the disable denoiser and TAA commands under ``[SystemSettings]`` in Engine.ini

---

RT problems for AMD fixed with driver version 26.2.2
