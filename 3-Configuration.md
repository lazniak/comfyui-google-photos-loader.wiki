# Configuration

This guide will walk you through the process of configuring the ComfyUI Google Photos Loader plugin to work with your Google Cloud Project.

## Setting up Google Cloud Project

1. Go to the [Google Cloud Console](https://console.cloud.google.com/).
2. Create a new project or select an existing one.
3. Enable the Google Photos Library API for your project:
   - In the sidebar, navigate to "APIs & Services" > "Library".
   - Search for "Google Photos Library API" and enable it.
4. Create credentials (OAuth 2.0 Client ID) for a desktop application:
   - Go to "APIs & Services" > "Credentials".
   - Click "Create Credentials" and select "OAuth client ID".
   - Choose "Desktop app" as the application type.
   - Give your client ID a name and click "Create".
5. Download the client configuration and save it as `client_secrets.json`.

## Configuring the Plugin

1. Place the `client_secrets.json` file in the plugin directory. The default path is:

   ```
   /path/to/ComfyUI/custom_nodes/comfyui-google-photos-loader/client_secrets.json
   ```

2. If you want to use a different location for the client secrets file, you can specify it when using the Google Photos nodes in ComfyUI.

## Authentication

The plugin uses OAuth 2.0 for authentication. The first time you use a Google Photos node, it will prompt you to authenticate:

1. A URL will be provided in the ComfyUI console.
2. Open this URL in your web browser.
3. Log in to your Google account and grant the necessary permissions.
4. You'll be redirected to a local page with an authorization code.
5. The plugin will automatically capture this code and complete the authentication process.

The authentication token is securely stored for future use. You can manage authentication using the Google Photos Login/Logout node.

## Cache Configuration

The plugin uses a local cache to store processed images for faster access. You can configure the cache size and clear it using the Cache Manager node in ComfyUI.

Default cache directory:

```
/path/to/ComfyUI/custom_nodes/comfyui-google-photos-loader/image_cache
```

## Next Steps

Once you have completed the configuration:

1. Start ComfyUI and verify that the Google Photos nodes are available.
2. Refer to the [Usage Guide](4-Usage) for detailed instructions on how to use each node.

If you encounter any issues during configuration, please check the [Installation](2-Installation) page for troubleshooting tips or [open an issue](https://github.com/lazniak/comfyui-google-photos-loader/issues) on our GitHub repository.