# Custom post rendering
UIKit provides default renderers for the core data types: text, image, and file. It also provides a way to render your own UI for your custom post.

## Post Structure
A single post UI is composed of 1 or more blocks. This allows reusability of block components such as header or footer which can be shared by different kinds of posts.

### Text post structure
![](https://2150428603-files.gitbook.io/~/files/v0/b/gitbook-x-prod.appspot.com/o/spaces%2F-MX0mOAVWkotGme0iRzu%2Fuploads%2FZ5O17DtT2D4qDZKKhGLD%2Fdivision.png?alt=media&token=2a4c9960-2d30-4e0e-94cb-7d1b8110616e)

This is an example of an image post which contains three tableview cells. Top cell represents the header, middle cell contains content and bottom cell is footer cell.


| :memo:        | For now, we only export footer from `UIKit - AmityPostEngagementBar`.      |
|---------------|:------------------------|

## Creating UI for custom posts

First, you need to create your custom renderer.

```js
import { AmityPostContainer, AmityPostEngagementBar } from '@amityco/ui-kit';

function CustomPostRenderer({ className, post }) {
  return (
    <AmityPostContainer className={className}>
      ...

      <AmityPostEngagementBar postId={post.postId} />
    </AmityPostContainer>
  );
}
```

Then, you need to pass your renderer into `AmityUiKitProvider`

```js
function MyApp() {
  return (
    <AmityUiKitProvider
      postRenderers={{
        customPostDataType: CustomPostRenderer,
        image: CustomImagePostRenderer,
      }}
    >
      ...
    </AmityUiKitProvider>
  );
}
```
