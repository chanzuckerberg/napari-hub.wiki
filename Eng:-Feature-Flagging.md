Feature flagging is a practice of hiding in-progress features in production,
allowing us to toggle features on or off at runtime without deploying new code.

Feature flagging code decouples feature release from the deployment process,
making it possible to release features any time outside of the deployment
window. Additionally, it allows us to easily rollback features in
production when critical bugs are found.

Feature flags also allow us to dynamically configure features at runtime. For
example, the napari hub banner is a feature flag where the message is a
configuration value we can change.

## Split.io

[Split.io](https://split.io) is the feature flagging service that the napari
hub uses for features.

### Flags

Flags in Split.io are called
splits, and can be created in the UI using the `Create Split` button.

<img width="433" alt="image" src="https://user-images.githubusercontent.com/2176050/212530399-255a39ae-6c79-45c4-a124-e25ac69c1ae8.png">

<img width="796" alt="image" src="https://user-images.githubusercontent.com/2176050/212530367-6ff92f53-3f6f-4551-8cd1-b1a39bdfa8a6.png">

### Environments

There are 3 environments for each deployment environment of the hub:

<img width="337" alt="image" src="https://user-images.githubusercontent.com/2176050/212530668-b4240c5f-58ef-46b4-9eb0-fa0ad8d315d3.png">

### Enabling a feature

To enable a feature flag, you can set the targeting rule to `on`:

<img width="456" alt="image" src="https://user-images.githubusercontent.com/2176050/212530967-9618ee10-b99e-425c-b5dd-829c61f01ef9.png">

### Flag Configuration

To add configuration to a flag, you can set a custom JSON in the treatment for
when the flag is `on`:

<img width="991" alt="image" src="https://user-images.githubusercontent.com/2176050/212531082-be91ad59-8242-4d3a-a629-542d0ceb9271.png">

## Server Side Rendering (SSR)

In order for the frontend to render properly, we need to integrate it with the
hub's SSR framework. This works by fetching the feature flags on the server,
rendering the UI via SSR, and hydrating the browser UI using the feature flags
from the server.

This is important because if we only fetched the feature flags on the browser,
the Next.js server would throw error due to a UI mismatch between the client and
server. When rendering the UI, the resulting HTML needs to match for hydration
to work. Otherwise, we'd be rendering the old UI on the server and then
rendering the new UI on the browser, negating the performance benefits of
hydration in SSR.

This is also beneficial to us from a security perspective because accessing the
feature flags requires a Split.io API token. While it is is possible to use a
browser token for Split.io that is more secure than a normal API token, it is
still a lot more secure fetching it on the hub server so the API token is not
exposed in the frontend.

## How to use in React?

The following hooks can be used for accessing the value or config of a feature flag:

```ts
/**
 * Hook to check if a feature flag is enabled.
 */
export function useIsFeatureFlagEnabled(key: FeatureFlagKey): boolean

/**
 * Hook to check if a feature flag is enabled.
 */
export function useFeatureFlagConfig<T = Record<string, unknown>>;
```

The `useIsFeatureFlagEnabled()` hook can be used for conditionally rendering code. It can be used within
custom hooks or for rendering different UIs:

```ts
// useAppBarLinks.ts
const isCollectionsEnabled = useIsFeatureFlagEnabled('collections')

if (isCollectionsEnabled) {
  return [links.PLUGINS, links.COLLECTIONS]
}

return [links.ABOUT, links.FAQ]
```

```tsx
// PluginPage.tsx
const isActivityDashboardEnabled = useIsFeatureFlagEnabled('activityDashboard')

isActivityDashboardEnabled ? <PluginTabs /> : <PluginPageContent />
```

The `useFeatureFlagConfig()` hook can be used for changing the runtime value within a hook or component:

```tsx
interface BannerConfig {
  message?: string
}

export function Banner() {
  const banner = useFeatureFlagConfig<BannerConfig>('banner')

  if (!banner?.message) {
    return <></>
  }

  return (
    <div
      className={clsx(
        'flex items-center justify-center w-full p-4',
        'bg-hub-primary-200 text-center'
      )}
    >
      <Markdown>{banner?.message}</Markdown>
    </div>
  )
}
```

## Local Development

For local development, you can use the dev environment for accessing feature
flags. However, this requires an API token and so only CZI employees and
contractors would have access. You can set this by opening the `.env` file and
setting the token:

```
SPLIT_IO_SERVER_KEY=<token>
```

To run the hub locally without Split.io, you can use the `SPLIT_IO_ENABLED` flag
to disable it. When it's disabled, all flags will be enabled by default. You can
disable specific features by using query parameter overrides.

```
SPLIT_IO_ENABLED=false yarn dev
```

## Cleanup

Feature flags should eventually be cleaned up so that we can remove unused code.
Having too many flags adds a lot of overhead for the developer because
contributors will end up either not knowing where to implement a new feature, or
having to duplicate the effort in multiple places.

## Query Parameter Overrides

The value of the feature flag can be overridden by setting a query parameter. To
enable a feature flag, use the `--enable-feature=<flag-key>` parameter. To
disable a flag, use the `--disable-feature=<flag-key>` parameter.

For example, the following URL enables collections:

https://www.napari-hub.org/?enable-feature=collections

And the following URL enables the activity dashboard but disables npe2:

https://www.napari-hub.org/plugins/napari-spreadsheet?disable-feature=npe2&enable-feature=activityDashboard

Parameters can be stacked, so you can enable and disable any combination of feature flags.
