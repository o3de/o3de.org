---
title: Gradient Global Illumination (IBL) Component
linktitle: Gradient Global Illumination (IBL)
description: 'Open 3D Engine (O3DE) Gradient Global Illumination (IBL) component reference.'
toc: true
---

The **Gradient Global Illumination (IBL)** component provides color-based global illumination through *image-based lighting (IBL)*. The component generates a gradient from three colors: **High (Zenith)**, **Mid (Horizon)**, and **Low (Nadir)**.

You can set the colors and other properties at runtime through the `GradientGlobalIlluminationComponentRequestBus` EBus interface.

## Provider

[Atom Gem](/docs/user-guide/gems/reference/rendering/atom/atom/)


## Properties

![Gradient Global Illumination (IBL) component properties](/images/user-guide/components/reference/atom/gradient-global-illumination-properties-ui.png)

| Property | Description | Value | Default |
|-|-|-|-|
| **Gradient Colors** | The three colors that make up the gradient. |  |  |
| **High (Zenith)** | The color at the top of the sky gradient. | Color | `217,242,255` |
| **Mid (Horizon)** | The color at the horizon of the sky gradient. | Color | `51,77,140` |
| **Low (Nadir)** | The color at the bottom of the sky gradient. | Color | `13,15,20` |
| **Settings** | The brightness and quality of the lighting. |  |  |
| **Exposure** | The exposure of the IBL, in exposure value (EV) stops. Each stop doubles or halves the light intensity. Set the minimum value to dim the ambient light to black. The slider range ends at `5.0`. To set a higher value, enter it in the field. | Float: `-20.0` to `20.0` | `0.0` |
| **Resolution** | The size of each cubemap face, in pixels. Higher values give sharper ambient detail, but reduce performance. In `CPU` mode, the value snaps to the nearest power of two. | Int: `4` to `256` | `64` |
| **Advanced** | How the component generates the gradient. |  |  |
| **Update Mode** | The processor that generates the gradient. Both modes update the gradient only when an input changes. `CPU` mode doesn't support texture layers. `GPU` mode combines the gradient with the texture layers. If `GPU` mode isn't available, the component uses `CPU` mode. | `CPU`, `GPU` | `CPU` |
| **Detail Texture** | An optional texture layer over the gradient that affects both diffuse and specular lighting. Available only when **Update Mode** is `GPU`. |  |  |
| **Texture** | The image to blend over the gradient. The image type must match **Mapping**: use a cubemap for `Cubemap`, or a 2D texture for `Tiled` and `Equirectangular`. If the type doesn't match, the component ignores the layer. | A `.streamingimage` product asset | None |
| **Mapping** | How the texture wraps around the environment. `Tiled` repeats a 2D texture on each cube face. `Equirectangular` wraps a 2D texture around the whole sphere. `Cubemap` samples a cubemap by direction. | `Tiled`, `Equirectangular`, `Cubemap` | `Equirectangular` |
| **Blend** | How the texture combines with the gradient color beneath it. `Replace` uses the texture alone. | `Multiply`, `Add`, `Screen`, `Overlay`, `Replace` | `Overlay` |
| **Strength** | The blend weight of the detail layer. `0.0` shows only the gradient. `1.0` applies the blend fully. | Float: `0.0` to `1.0` | `1.0` |
| **Specular Texture** | An optional texture layer that affects specular reflections only. Available only when **Update Mode** is `GPU`. |  |  |
| **Texture** | The image to blend into specular reflections. The image type must match **Mapping**: use a cubemap for `Cubemap`, or a 2D texture for `Tiled` and `Equirectangular`. If the type doesn't match, the component ignores the layer. | A `.streamingimage` product asset | None |
| **Mapping** | How the texture wraps around the environment. `Tiled` repeats a 2D texture on each cube face. `Equirectangular` wraps a 2D texture around the whole sphere. `Cubemap` samples a cubemap by direction. | `Tiled`, `Equirectangular`, `Cubemap` | `Equirectangular` |
| **Blend** | How the texture combines with the base color, which is the gradient and any detail layer. `Replace` uses the texture alone. | `Multiply`, `Add`, `Screen`, `Overlay`, `Replace` | `Overlay` |
| **Strength** | The blend weight of the specular layer. `0.0` matches the diffuse color. `1.0` applies the blend fully. | Float: `0.0` to `1.0` | `1.0` |

## CPU and GPU update modes

The **Advanced** > **Update Mode** property offers a `CPU` or `GPU` option. We recommend `CPU` mode for low-end hardware, and `GPU` mode for mid-range and high-end hardware.

We also recommend `GPU` mode for live updates, such as color changes every frame.

When you change to `GPU` mode, the component shows two optional property groups: **Detail Texture** and **Specular Texture**. Use these textures to add variation to the otherwise smooth color gradient that surrounds the environment.

![Gradient Global Illumination (IBL) component properties in GPU mode](/images/user-guide/components/reference/atom/gradient-global-illumination-gpu-properties-ui.png)


## GradientGlobalIlluminationComponentRequestBus

Use the following request functions with the `GradientGlobalIlluminationComponentRequestBus` EBus interface to communicate with Gradient Global Illumination (IBL) components in your game.

| Method Name | Description | Parameter | Return | Scriptable |
|-|-|-|-|-|
| `SetLowColor` | Sets the **Low (Nadir)** color. | Color | None | Yes |
| `GetLowColor` | Returns the **Low (Nadir)** color. | None | Color | Yes |
| `SetMidColor` | Sets the **Mid (Horizon)** color. | Color | None | Yes |
| `GetMidColor` | Returns the **Mid (Horizon)** color. | None | Color | Yes |
| `SetHighColor` | Sets the **High (Zenith)** color. | Color | None | Yes |
| `GetHighColor` | Returns the **High (Zenith)** color. | None | Color | Yes |
| `SetGradientColors` | Sets all three colors. | Low: Color, Mid: Color, High: Color | None | Yes |
| `SetExposure` | Sets the exposure. | Float | None | Yes |
| `GetExposure` | Returns the exposure. | None | Float | Yes |
| `SetFaceResolution` | Sets the resolution. | Float: `4` to `256` | None | Yes |
| `GetFaceResolution` | Returns the resolution. | None | Float | Yes |
| `SetUpdateMode` | Sets the update mode. | Int: `0` (`CPU`), `1` (`GPU`) | None | Yes |
| `GetUpdateMode` | Returns the update mode. | None | Int | Yes |
| `SetDetailTextureAssetId` | Sets the detail texture. | Asset ID | None | Yes |
| `GetDetailTextureAssetId` | Returns the detail texture. | None | Asset ID | Yes |
| `SetDetailMapping` | Sets the detail mapping. | Int: `0` (`Tiled`), `1` (`Equirectangular`), `2` (`Cubemap`) | None | Yes |
| `GetDetailMapping` | Returns the detail mapping. | None | Int | Yes |
| `SetDetailBlend` | Sets the detail blend. | Int: `0` (`Multiply`), `1` (`Add`), `2` (`Screen`), `3` (`Overlay`), `4` (`Replace`) | None | Yes |
| `GetDetailBlend` | Returns the detail blend. | None | Int | Yes |
| `SetDetailStrength` | Sets the detail strength. | Float: `0.0` to `1.0` | None | Yes |
| `GetDetailStrength` | Returns the detail strength. | None | Float | Yes |
| `SetSpecularTextureAssetId` | Sets the specular texture. | Asset ID | None | Yes |
| `GetSpecularTextureAssetId` | Returns the specular texture. | None | Asset ID | Yes |
| `SetSpecularMapping` | Sets the specular mapping. | Int: same as `SetDetailMapping` | None | Yes |
| `GetSpecularMapping` | Returns the specular mapping. | None | Int | Yes |
| `SetSpecularBlend` | Sets the specular blend. | Int: same as `SetDetailBlend` | None | Yes |
| `GetSpecularBlend` | Returns the specular blend. | None | Int | Yes |
| `SetSpecularStrength` | Sets the specular strength. | Float: `0.0` to `1.0` | None | Yes |
| `GetSpecularStrength` | Returns the specular strength. | None | Float | Yes |


## Limitations

* You can't add a Gradient Global Illumination (IBL) component and a [**Global Skylight (IBL)**](/docs/user-guide/components/reference/atom/global-skylight-ibl/) component to the same entity.

* The Gradient Global Illumination (IBL) component overrides the visuals of the Global Skylight (IBL) component.

* Only the most recently activated Gradient Global Illumination (IBL) component lights the scene.

* Specular reflections don't blur with surface roughness.

* Texture layers work only in `GPU` mode.
