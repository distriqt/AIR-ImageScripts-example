# AIR-ImageScripts Example

An example repository demonstrating how to generate iOS and Android icon and launch assets for an Adobe AIR application using the [`distriqt/AIR-ImageScripts`](https://github.com/distriqt/AIR-ImageScripts) GitHub Action.

## Structure

```text
.github/
  workflows/
    generate-icons.yml       # Copied verbatim from distriqt/AIR-ImageScripts
icons-src/
  app/
    icon-foreground.png      # 1024x1024 transparent foreground layer
    icon-background.png      # 1024x1024 opaque background layer
    icon-monochrome.png      # 1024x1024 monochrome layer for themed/tinted icons
    icon-dark.png            # 1024x1024 iOS dark mode icon
    launch.png               # 2400x2400 launch screen image
```

## Running the Workflow

1. Push this repository to GitHub.
2. Open **Actions → Generate App Icons → Run workflow**.
3. Optionally enter `app_folder` (for example, `app`), or leave it blank to generate assets for every folder under `icons-src/`.
4. Once the workflow completes, download the generated artifact (`icons-1`) from the workflow run's **Artifacts** section.

To support multiple applications in one repository, add additional folders under `icons-src/` (for example, `icons-src/another-app/`). The `discover` job automatically creates a macOS matrix job and artifact for each application folder.

## Generated Outputs

Each downloaded artifact contains:

- `Assets.car` — compiled iOS asset catalog (app icons including dark/tinted variants and launch image)
- `LaunchScreen.storyboardc/` — compiled iOS launch storyboard
- `icons/` — classic AIR icon sizes (`icon16x16.png` through `icon1024x1024.png`)
- `res/` — Android adaptive (`mipmap-anydpi-v26`) and density-bucket (`mipmap-mdpi` through `mipmap-xxxhdpi`) icon resources

## Using the Generated Assets in AIR

Copy the downloaded files into your AIR application source/package directory and reference them in your application descriptor:

- **Icons**: add the `<icon>` entries pointing to `icons/icon<size>x<size>.png`.
- **iOS Launch Storyboard**: add `UILaunchStoryboardName` set to `LaunchScreen` inside `<iPhone><InfoAdditions>`.
- **Android Resources**: add `<resdir>res</resdir>` inside `<android>`.

See [`distriqt/AIR-ImageScripts`](https://github.com/distriqt/AIR-ImageScripts) for full configuration details and all available action inputs.
