# Configuration

## Setting up Google Cloud Project

1. Go to the [Google Cloud Console](https://console.cloud.google.com/).
2. Create a new project or select an existing one.
3. Enable the Google Photos Library API for your project.
4. Create credentials (OAuth 2.0 Client ID) for a desktop application.
5. Download the client configuration and save it as `client_secrets.json` in the plugin directory.

## Configuring the Plugin

1. Place the `client_secrets.json` file in the plugin directory. The default path is set in [google_photos_loader.py](google_photos_loader.py):

   ```python
   client_secrets_file = os.path.join(PLUGIN_DIR, "client_secrets.json")
   ```

2. If you want to use a different location for the client secrets file, you can specify it when using the Google Photos nodes in ComfyUI.

## Authentication

The plugin uses OAuth 2.0 for authentication. The first time you use a Google Photos node, it will prompt you to authenticate:

1. A URL will be provided in the ComfyUI console.
2. Open this URL in your web browser.
3. Log in to your Google account and grant the necessary permissions.
4. You'll be redirected to a local page with an authorization code.
5. The plugin will automatically capture this code and complete the authentication process.

The authentication token is securely stored for future use. You can manage authentication using the Google Photos Login/Logout node [google_photos_utils.py](google_photos_utils.py).

## Cache Configuration

The plugin uses a local cache to store processed images for faster access. You can configure the cache size and clear it using the Cache Manager node [google_photos_utils.py](google_photos_utils.py).

Default cache directory:

```python
CACHE_DIR = os.path.join(PLUGIN_DIR, "image_cache")
```

You can adjust the maximum cache size or clear the cache entirely through the Cache Manager node in ComfyUI.