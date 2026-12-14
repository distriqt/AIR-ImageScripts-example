# AIR-ImageScripts Example

An example Adobe AIR application repository demonstrating how to automatically generate iOS and Android icon and launch assets into `src/` via a Pull Request using the [`distriqt/AIR-ImageScripts`](https://github.com/distriqt/AIR-ImageScripts) GitHub Action.

## Structure

```text
.github/
  workflows/
    generate-icons.yml       # Generates assets into src/ and opens a Pull Request
resources/
  icons-src/
    icon-foreground.png      # 1024x1024 transparent foreground layer
    icon-background.png      # 1024x1024 opaque background layer
    icon-monochrome.png      # 1024x1024 monochrome layer for themed/tinted icons
    icon-dark.png            # 1024x1024 iOS dark mode icon
    launch.png               # 2400x2400 launch screen image
src/
  Main.as                    # Application entry point
  Assets.car                 # Generated iOS asset catalog
  LaunchScreen.storyboardc/  # Generated iOS launch storyboard
  icons/                     # Generated classic AIR icons
  res/                       # Generated Android adaptive & density icons
```

## Setup

Before running the workflow for the first time, enable Pull Request creation for GitHub Actions in your repository:

1. Open **Settings → Actions → General → Workflow permissions**.
2. Enable **Allow GitHub Actions to create and approve pull requests**.

## Running the Workflow

- **Automatic**: Push changes to any file under `resources/icons-src/` on `main`.
- **Manual**: Open **Actions → Update App Icons → Run workflow**.

The workflow runs `distriqt/AIR-ImageScripts@v2` on `macos-latest`, writes the generated assets directly into `src/`, and opens (or updates) a Pull Request on the `chore/update-app-icons` branch containing only the updated icon and launch assets.

## Generated Outputs

When merged, `src/` contains:

- `src/Assets.car` — compiled iOS asset catalog (app icons including dark/tinted variants and launch image)
- `src/LaunchScreen.storyboardc/` — compiled iOS launch storyboard
- `src/icons/` — classic AIR icon sizes (`icon16x16.png` through `icon1024x1024.png`)
- `src/res/` — Android adaptive (`mipmap-anydpi-v26`) and density-bucket (`mipmap-mdpi` through `mipmap-xxxhdpi`) icon resources

## Using the Generated Assets in AIR

Reference the generated files in your application descriptor (`src/Main-app.xml`):

- **Icons**: add `<icon>` entries pointing to `icons/icon<size>x<size>.png`.
- **iOS Launch Storyboard**: add `UILaunchStoryboardName` set to `LaunchScreen` inside `<iPhone><InfoAdditions>`.
- **Android Resources**: add `<resdir>res</resdir>` inside `<android>`.

See the [`distriqt/AIR-ImageScripts` GitHub Action Tutorial](https://github.com/distriqt/AIR-ImageScripts/blob/master/docs/github-action-tutorial.md) for full configuration details and alternative CI packaging workflows.
