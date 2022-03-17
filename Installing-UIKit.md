# The UiKitProvider

At the core of your project, you will need to import and decorate your application with the `UiKitProvider`.

```js
import { UiKitProvider } from ‘@amityco/ui-kit’

export default function App() {
  return <UiKitProvider>
    <YourApp />
  </UiKitProvider>
}
```

| :memo:        | AmityUIKit already includes our SDK. Don’t install AmitySDK separately if you have already installed the UIKit.      |
|---------------|:------------------------|

# Using the UIKit

You can use the UIKit components with this code:
```js
<AmityUiKitProvider key={userId} apiKey={apiKey} userId={userId}>
    <AmityUiKitSocial />
</AmityUiKitProvider>
```

| :memo:        | Check this [sample code](https://github.com/AmityCo/Amity-Social-Cloud-Web-Sample-Apps/blob/main/ui-kit-app/src/App.js) in our web sample application.      |
|---------------|:------------------------|

