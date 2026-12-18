# Nuit API

Nuit exposes a small client-side API for mods that want to register skybox schemas or manage skyboxes at runtime.
The public API lives under `me.flashyreese.mods.nuit.api` and `me.flashyreese.mods.nuit.api.skyboxes`.

The API is beta for the 1.0.0 line. Prefer the documented entry points below and avoid depending on internal render classes.

## Dependency

Use the loader artifact for the platform you are building against.

```gradle
repositories {
    maven {
        url = "https://maven.flashyreese.me/snapshots"
    }
}

dependencies {
    modImplementation "me.flashyreese.mods:nuit-fabric:${nuit_version}"
    // or: modImplementation "me.flashyreese.mods:nuit-neoforge:${nuit_version}"
}
```

## Main Entry Point

```java
NuitApi api = NuitApi.getInstance();
```

`NuitApi.getApiVersion()` currently returns `1`.

## Registering A Skybox Type

The canonical registration path is `NuitApi.registerSkyboxType(...)`.
```java
public final class ExampleClient {
    public static final SkyboxType<ExampleSkybox> EXAMPLE_SKYBOX = NuitApi.registerSkyboxType(
            Identifier.fromNamespaceAndPath("example", "example_skybox"),
            1,
            ExampleSkybox.CODEC
    );
}
```

Skybox type identifiers are normal Minecraft identifiers. If the namespace is omitted in resource JSON, Nuit resolves the type under the `nuit` namespace.

## Runtime Skyboxes

```java
NuitApi api = NuitApi.getInstance();
Identifier id = Identifier.fromNamespaceAndPath("example", "runtime_skybox");

api.addSkybox(id, skybox);              // cleared on resource reload
api.addPermanentSkybox(id, skybox);     // survives resource reload
api.removeSkybox(id);
api.removePermanentSkybox(id);
api.getSkybox(id);
api.getSkyboxes();
api.getActiveSkyboxes();
api.getCurrentSkybox();                 // Optional<Skybox>
```

Use `parseSkybox(id, jsonObject)` when you want Nuit to decode JSON without immediately adding the result.

## Skybox Interfaces

### `Skybox`

Base lifecycle contract:

```java
public interface Skybox {
    default int getLayer() { return 0; }
    void tick(ClientLevel level);
    boolean isActive();
    default void reset() { }
}
```

Lower layers render first. Override `reset()` to stop transient effects and clear activation state when a skybox is
removed, resources reload, Nuit is disabled, or the client disconnects or changes levels. The instance may be ticked
again after reset, including permanent skyboxes, so it must remain reusable.

### `RenderableSkybox`

Implement this when the skybox draws during Nuit's sky render pass:

```java
public interface RenderableSkybox extends Skybox {
    void render(SkyboxRenderContext context);
}
```

### `NuitSkybox`

Use this for Nuit-style skyboxes with alpha, properties, and conditions:

```java
public interface NuitSkybox extends RenderableSkybox {
    float getAlpha();
    void updateAlpha(ClientLevel level);
    Properties getProperties();
    Conditions getConditions();
}
```

`AbstractSkybox` implements the standard Nuit alpha and condition behavior, plus optional attached sound playback.
Access settings through `getProperties().sound()`, which returns `Optional<SoundSettings>`. Audio settings belong to the
shared `Properties` record and its codec, so skybox types do not need separate sound fields or constructor parameters.
`SoundSettings.volumeMode()` returns a `SoundVolumeMode` enum, defaulting to `FADE_AND_CONDITION`.
`SoundVolumeMode.calculate(fadeAlpha, conditionAlpha)` computes the volume; `usesFadeAlpha()` and
`usesConditionAlpha()` identify which sources control playback. Attached audio follows those sources independently
of visual activation. The enum codec rejects unknown mode names.
See the [sound schema](schema.md#sound) for the `properties.sound` resource format.

Custom subclasses overriding `tick(ClientLevel)` or `reset()` must call the corresponding superclass method to update
and clean up attached sounds. `AbstractSkybox.reset()` also clears alpha and condition transition state, allowing a
fresh activation when the instance is ticked again.

### `SkyboxTextureProvider`

Implement this when Nuit should preload and release textures used by your skybox:

```java
public interface SkyboxTextureProvider {
    Collection<Identifier> getTexturesToRegister();
}
```

## Render Context

`SkyboxRenderContext` is the public render boundary. It exposes extracted frame state and stable vanilla helpers.

Read the extracted level and camera values from the context while rendering.

```java
// Extracted frame state
context.tickDelta();
context.gameTime();
context.sunAngle();              // vanilla sun angle, degrees
context.skyAngle();              // sun angle following the active sun decoration's celestial controller
context.skyColor();
context.sunriseAndSunsetColor();
context.belowHorizon();
context.moonPhase();
context.starBrightness();
context.endFlashIntensity();     // 0 without an End flash
context.endFlashXAngle();
context.endFlashYAngle();

// The skybox being rendered, as extracted for this frame
context.alpha();                 // 1 for skyboxes without an alpha
context.rotation();              // from properties.rotation; identity without properties
context.rotatedModelViewMatrix();

context.skyModelViewStack();
context.applyFog();
context.renderSkyDisc(rgbColor);
context.renderSkyDisc(rgbaColor);
context.renderDarkDisc();
context.renderStars(brightness, poseStack);
context.renderEndFlash(intensity, xAngle, yAngle);
context.endSkyTexture();
```

Do not depend on Nuit's internal `NuitRenderBackend` or `NuitRenderPipelines` as public API unless you are working inside Nuit itself. Those classes may change with Minecraft renderer changes.

## Minimal Renderable Example

```java
public final class ExampleSkybox implements RenderableSkybox {
    public static final Codec<ExampleSkybox> CODEC = Codec.unit(ExampleSkybox::new);

    @Override
    public void tick(ClientLevel level) {
    }

    @Override
    public boolean isActive() {
        return true;
    }

    @Override
    public int getLayer() {
        return 100;
    }

    @Override
    public void render(SkyboxRenderContext context) {
        context.applyFog();
        // Draw sky geometry here, or call supported context helpers.
    }
}
```

## JSON For A Registered Type

```json
{
  "schemaVersion": 1,
  "type": "example:example_skybox"
}
```
