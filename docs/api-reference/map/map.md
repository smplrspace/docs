---
sidebar_label: Overview
slug: overview
sidebar_position: 1
---

# Embedding the map viewer

:::warning

This is a beta version, the API could change anytime with no backward compatibility, as we are still actively developing the map viewer. If you rely on this in production, please [get in touch](mailto:support@smplrspace.com) so we can take your usage into account and communicate to you any upcoming changes.

:::

Smplr.js makes a `smplr` object available on the global scope. One of the classes provided under this object is the `Map` class. It provides the API necessary to render the Smplrspace map viewer, a custom pre-configured Mapbox-based map which provide all the feature of Mapbox, including their 3D buildings, plus Smplrspace specific features to render your spaces, add data layers, and more.

## Constructor

To create a Map instance, initialise it as follow.

```ts
const map = new smplr.Map({
  clientToken: string
  containerId?: string
  container?: HTMLElement
  disableErrorReporting?: boolean
}) => Map
```

- `clientToken` is an API token that is used to authenticate client-side requests. It is safe to have it exposed in your client code. You can manage your organisation's tokens in the Smplrspace app, by heading to the Developers page from the main menu. [More info](/guides/embedding#client-tokens).
- `containerId` is the "id" of the html "div" container where smplr.js should render the viewer, something like "smplr-container" that can be found in your html. Only ids are supported, not classes.
- `container` is an alternative to `containerId` that lets you provide the HTML element directly instead of an id.
- `disableErrorReporting` - _optional_ - can be set to "true" to disable the automated reporting of errors to our 3rd party error tracking tool, [Sentry](https://sentry.io/). We have discovered that Sentry's instrumentation could make it seem as if all network requests originated from smplr.js. Unfortunately, there is nothing simple we can do on our side to avoid that. If this is an issue for you, you can disable Sentry altogether. The tradeoff is that we will not automatically detect errors hapenning in your integration, and you may need to be more proactive to report them for us to roll out fixes. This option stops Sentry, and with it the error logs that smplr.js forwards to our logging provider, Datadog, when Sentry catches an error. smplr.js still sends its other operational logs to Datadog. Those logs do not include the visitor's IP address, and they identify the page by its origin only, with no path, query string or referrer.

## Interactive map viewer session

### Start the viewer

To initiate an interactive viewer session, use the following code.

```ts
map.startViewer({
  spaceIds?: string[]
  hash?: boolean | string
  fitNewSpacesInScreen?: boolean
  loadingMessage?: string
  forceLoader?: boolean
  onReady?: () => void
  onSpacesReady?: ({ spaceIds }: { spaceIds: string[] }) => void
  onError?: (errorMessage: string) => void
  onSpaceClick?: ({ space, levelIndex }: { space: object | undefined; levelIndex: number }) => void
  hideNavigationButtons?: boolean
  hideLevelPicker?: boolean
  hideControls?: boolean
  controlsPosition?: 'top-left' | 'top-right' | 'bottom-left' | 'bottom-right' | 'center-left' | 'center-right'
  legendPosition?: 'top-left' | 'top-right' | 'bottom-left' | 'bottom-right'
  cameraPlacement?: PartialMapCameraPlacement
  search?: boolean
  protectScroll?: boolean
  map3dBuildings?: boolean
  enableSatelliteButton?: boolean
  controlsTheme?: 'light' | 'dark' | 'auto'
  theme?: 'light' | 'dark'
  timeOfDay?: TimeOfDayOptions
}) => Promise<void>
```

- `spaceIds` - _optional_ - lets you specify the Smplrspace ID ("spc_xxx") of the spaces to render on the map when initializing the viewer. You can also do that dynamically as described on the [Building page](/api-reference/map/buildings).
- `hash` - _optional_ - lets you choose whether to automatically sync the map location to the hash fragment of the page's URL. This makes it for easy to share links to specific map locations. It relies on Mapbox's corresponding [parameter](https://docs.mapbox.com/mapbox-gl-js/api/map/#map-parameters) which supports turning it on (the hash would be the whole URL hash), or providing a custom hash key to avoid conflict with other hash parameters. _Default value: false_.
- `fitNewSpacesInScreen` - _optional_ - lets you choose whether to automatically recenter the map to fit all the spaces when the spaces rendered on the map change. You can also center the map using [`fitAllSpacesInScreen`](#fit-all-spaces-in-screen). When the spaces passed to `startViewer` appear after `onReady` and the camera has moved in the meantime, we leave the camera where it is. _Default value: true._
- `loadingMessage` - _optional_ - lets you override the text displayed while the space is loading. This can be change dynamically as well, see [UI controls](#ui-controls). _Default value: "Loading map"_.
- `forceLoader` - _optional_ - provides programmatic control to whether the loader should be displayed or not. By default we display it while loading the map and initial spaces provided by `spaceIds`, but you can control this if you load your own data as well. This option is more of a forced initial state, and then you can be change whether the loader is visible dynamically, see [UI controls](#ui-controls). _Default value: false._
- `onReady` - _optional_ - is called once the map is ready, so that you can call the methods of the viewer. You may alternatively use the promise returned by startViewer, which resolves at the same moment. When you pass two or more spaces, they can appear on the map after `onReady`, so use `onSpacesReady` to act on them.
- `onSpacesReady` - _optional_ - is called once the spaces passed to `startViewer` are on the map, and again after each [`addSpacesById`](/api-reference/map/buildings#add-spaces-by-id). `spaceIds` lists all the spaces on the map, and a space that could not be loaded is not in the list. `onSpacesReady` is always called after `onReady`, and after any automatic framing of the spaces is over, so this is the place to call [`flyToSpace`](#focus-on-a-specific-space). If you add spaces several times in a row, or while other spaces are still loading, you can get a single call for all of them. It is not called when you remove spaces, or at the start if you pass no space.
- `onError` - _optional_ - is called if an error occurs that crashes the viewer, or if the only space passed to `startViewer` cannot be loaded. In the second case the map still starts and `onReady` is called, but the promise returned by startViewer is rejected. The rejection carries no value, so please use `onError` to get the message.
- `onSpaceClick` - _optional_ - is called when the user clicks a 3D space, and provide data about which space and which level where clicked.
- `hideNavigationButtons` - _optional_ - set this to true if you want the user to control the camera but want to remove the navigation buttons. Mouse, touch and keyboard inputs will work while the buttons are hidden. _Default value: false_
- `hideLevelPicker` - _optional_ - set this to true if you want to remove the level picker from the viewer. Levels can still be controlled programmatically, so you could use your own buttons or logic. _Default value: false_
- `hideControls` - _optional_ - set this to true if you want to remove *all* control buttons from the viewer. _Default value: false_
- `controlsPosition` - _optional_ - lets you choose where the control buttons are rendered. _Default value: 'center-right'_
- `legendPosition` - _optional_ - lets you choose where the legend (if any is configured in the data layers) would be rendered. _Default value: 'top-left'_
- `cameraPlacement` - _optional_ - set the initial position and direction of the camera. See [camera controls](/api-reference/map/custom-ux#set-the-camera-placement) for more details.
- `search` - _optional_ - set this to true to add a search button on the top left corner of the map, letting you find places on the map by address, GPS coordinates, and more. This is using a custom Mapbox Geocoder, and clicking a result from the list will move the camera to the place of interest. _Default value: false_.
- `protectScroll` - _optional_ - lets you force users to use cmd/ctrl + scroll to zoom on desktop, and two fingers to interact with the viewer on touch screens (leaving one-finger scroll free for the page). This allows you implement cooperative gestures easily in apps where the viewer is part of a scrollable page.
- `map3dBuildings` - _optional_ - set this to false to disable Mapbox's 3D buildings rendering when starting the viewer. You can also control this dynamically using the methods described on the [Buildings page](/api-reference/map/buildings#control-3d-buildings). _Default value: true_.
- `enableSatelliteButton` - _optional_ - set this to true to add a satellite toggle button to the map controls. Clicking it switches between the Smplrspace default map style and satellite view. _Default value: false_.
- `controlsTheme` - _optional_ - lets you choose the colors of the control buttons: 'light' (white buttons), 'dark' (dark buttons) or 'auto', which turns them dark while the map is dark, at night or after [`setTheme('dark')`](#theme). The buttons also turn dark when a basement level is shown. _Default value: 'auto'_.
- `theme` - _optional_ - lets you start the map with its light or dark look, as [`setTheme`](#theme) does. You cannot pass both `theme` and `timeOfDay`.
- `timeOfDay` - _optional_ - lets you start the map with the sun at a given position. It takes the same options as [`setTimeOfDay`](#time-of-day).

Calling `startViewer` returns a `Promise` ([MDN docs](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Promise)) which resolves when the viewer is ready. This lets you use `Promise.then().catch()` or `async/await` with a `try/catch` block to react when the viewer is ready, or to handle errors that may occur. It is an alternative to providing `onReady` and `onError` callback methods. You may choose the option that suits the most your environment or coding style.

### Stop the viewer

To stop the viewer, dispose of resources it allocated, and clear the container in which it is rendered back to its original state, call the following function.

```ts
map.remove() => void
```

### Check if the viewer is ready

To check if the viewer is ready for API methods to be called, you can do:

```ts
map.isViewerReady() => boolean
```

It returns `true` from the moment `onReady` is called until you call `remove`. Before that, calling a method that needs the map throws an error. This is the case for reading and setting the camera position, flying to spaces, picking mode, adding and updating data layers, adding and removing spaces, the map style, 3D buildings, time of day, and theme. Some calls, such as zooming or removing a data layer, do not throw, but they may have no effect, so please wait for `onReady` before you call them. To set up the loader while the map loads, use the `loadingMessage` and `forceLoader` options of [`startViewer`](#start-the-viewer).

You can also check that the viewer has been started:

```ts
map.isViewerStarted() => boolean
```

It returns `true` as soon as you call `startViewer`, so it does not tell you that the viewer is ready.

## Picking mode

In order to know where a user clicks or taps on the map, you can enable picking mode. For example, this is useful if you have an admin interface to position items or draw on the map. Enabling picking mode is done as follows.

```ts
// call this after `onReady` has fired
map.enablePickingMode({
  onPick: ({ 
    coordinates: {
      lng: number
      lat: number
    }
    event: MapMouseEvent
  }) => void
}) => void
```

- `onPick` is called each time a click/tap event fires:
  - The `coordinates` object provides the location that was picked. It should be stored in your database and reused anytime you need to display data at this location.
  - The `event` value is the event object fired by Mapbox and is documented [here](https://docs.mapbox.com/mapbox-gl-js/api/events/#mapmouseevent).

Disabling picking mode is done as follow. For example, you would call `disablePickingMode` inside the `onPick` handler if you want to process a single pick event.

```ts
map.disablePickingMode() => void
```

You may refer to the [Add data elements](/examples/add-data-elements) example to see picking mode in action and understand the API. The example uses the space viewer, but the concepts are the same.

## Render buildings

See the dedicated functions you can call to render buildings [on this page](/api-reference/map/buildings).

## Data layers

The map viewer includes a full SDK to render data layers. Learn more [on this page](/api-reference/map/data-layers).

## Control the map location

### Focus on a specific space

You can change automatically "fly" the map to a specific space, by providing the space's identifier as follow:

```ts
map.flyToSpace(spaceId: string, options?: FlyToSpaceOptions) => void

type FlyToSpaceOptions = EasingOptions & {
  motion?: 'jump' | 'fly' | 'ease'
}
```

- `spaceId` - unique identifier of the space in Smplrspace, something like "spc_xxx". If that space is not on the map, the camera does not move and we log a warning in the console.
- `motion` - _optional_ - how the camera moves to the space. Use `jump` to move it instantly, `fly` to follow a curved, flight-like path, or `ease` to follow a straight path. _Default value: 'fly'._
- The other `options` are camera animation options, such as `speed`, `duration`, or `padding`, as per [Mapbox's documentation](https://docs.mapbox.com/mapbox-gl-js/api/map/#map%23flyto). Search `flyTo` on that page in case it doesn't navigate to it automatically.

:::warning Deprecation

The `animate` option of `flyToSpace` is deprecated and will be removed on June 29, 2027. Please use `motion: 'jump'` instead of `animate: false`, and remove `animate: true`, since the camera flies by default.

:::

### Fit all spaces in screen

You can change automatically "fly" the map to an overview point, showing all rendered spaces, as follow:

```ts
map.fitAllSpacesInScreen(options?: CameraMotionOptions) => void

type CameraMotionOptions =
  | { motion?: 'fly'; speed?: number }
  | { motion: 'jump' }
  | { motion: 'ease'; duration?: number }
```

- `motion` - _optional_ - how the camera moves to the overview point, with the same values as for [`flyToSpace`](#focus-on-a-specific-space). _Default value: 'fly'._
- `speed` - _optional_ - the speed of the `fly` movement.
- `duration` - _optional_ - the duration of the `ease` movement, in milliseconds.

In case there is a single space rendered, this method will be equivalent to calling [`flyToSpace`](#focus-on-a-specific-space) on that space.

## UI controls

The methods below throw an error right after `startViewer`, while the viewer itself is still loading. Please use the `loadingMessage` and `forceLoader` options of [`startViewer`](#start-the-viewer) to set the initial state.

### Change the loading message

You can change the loading message as follows. This does not change whether the loader is displayed.

```ts
map.updateLoadingMessage(message: string) => void
```

There is also the `loadingMessage` option on [`startViewer`](#start-the-viewer) to manage the initial state.

### Control the loader

You can control whether the loader is displayed or not with the following functions.

```ts
map.showLoader() => void
map.hideLoader() => void
```

There is also the `forceLoader` option on [`startViewer`](#start-the-viewer) to manage the initial state.

## Time of day

You can set the position of the sun, which changes the light, the shadows cast by the buildings, the sky, and how the windows of your spaces glow at night.

```ts
map.setTimeOfDay(options?: TimeOfDayOptions) => void

interface TimeOfDayOptions {
  preset?: 'night' | 'dusk' | 'dawn' | 'day'
  altitude?: number
  time?: Date | string
  date?: string
  timeZone?: string
  location?: { lat: number, lng: number }
}
```

Every option is optional. With no option at all, the sun is where it is right now at the center of the map. Choose the moment in one of two ways:

- `preset` picks a moment of the day. Each preset is a height of the sun above the horizon, found on the given `date` at the given `location`: 'night' is a sun 16 degrees below the horizon in the evening, 'dusk' is 8 degrees below in the evening, 'dawn' is 4 degrees above in the morning, and 'day' is 40 degrees above in the morning. Where the sun never reaches that height on that day (in the polar regions, for example), the closest moment of the day is used. `altitude` is an optional number of degrees, from -90 to 90, that replaces the height of the sun of the preset, and it is only valid together with `preset`.
- `time` picks an exact moment. It can be a `Date`, an ISO string with its offset like "2026-06-21T18:30:00+08:00" (in which case `date` and `timeZone` are not needed), or a clock time like "18:30".

The other options refine the moment:

- `date` is a day like "2026-06-21". _Default value: today_.
- `timeZone` is the time zone of a clock `time`, like "Asia/Singapore". Without it, the time is the local solar time of the `location`: 12:00 is when the sun is highest.
- `location` is where the sun is computed. _Default value: the center of the map_. When you do not provide it, the sun follows the map as users move it across the world.

You cannot use `preset` together with `time`, and the map throws an error for options that contradict each other or that are not valid.

```ts
// the sun at dusk, today
map.setTimeOfDay({ preset: 'dusk' })

// a summer evening in Singapore
map.setTimeOfDay({
  time: '18:30',
  date: '2026-06-21',
  timeZone: 'Asia/Singapore',
  location: { lat: 1.3521, lng: 103.8198 },
})

// right now, at the center of the map
map.setTimeOfDay({})
```

Call `setTimeOfDay` once the viewer is ready. To start the map with a given sun, use the `timeOfDay` option of [`startViewer`](#start-the-viewer) instead. The sun is kept when you change the map style, including through [`setStyle`](#changing-the-map-style). The last call to `setTimeOfDay` or `setTheme` wins.

:::note
The sun does not move on its own, so call `setTimeOfDay` again when you want another moment. A map style that is not built on Mapbox's Standard style keeps its own light.
:::

## Theme

```ts
map.setTheme(theme: 'light' | 'dark') => void
```

`setTheme('dark')` gives the map its night look, and `setTheme('light')` gives back the light of the map style. Use [`setTimeOfDay`](#time-of-day) instead when you want to choose the position of the sun. The last call to `setTimeOfDay` or `setTheme` wins. Call `setTheme` once the viewer is ready, or use the `theme` option of [`startViewer`](#start-the-viewer) to start the map with a given look.

With the default `controlsTheme` of 'auto', the control buttons turn dark together with the map. See [`startViewer`](#start-the-viewer).

## Full Mapbox SDK

The Smplrspace map viewer is built on top of [Mapbox GL JS](https://docs.mapbox.com/mapbox-gl-js/guides). We provide a number of features dedicated to Smplrspace use-cases, but you can also build anything you want by accessing the full Mapbox SDK as below:

```ts
map.mapbox() => mapboxgl.Map | undefined
```

It throws an error before you call `startViewer`, and it can return `undefined` until `onReady` is called.

The methods below are Smplrspace improved alternatives to the Mapbox ones.

### Changing the map style

Mapbox provides a `setStyle` method which works, but we recommend using ours instead so the Smplrspace managed elements automatically adapt to the new style. You should call it as below:

```ts
map.setStyle(style: string) => void
```

- `style` is a mapbox style url like "mapbox://styles/mapbox/satellite-streets-v12"

and you can use the below to revert to the default Smplrspace style:

```ts
map.setDefaultStyle() => void
```