# Usage Guide for ComfyUI Google Photos Loader

This guide provides detailed information on how to use each node in the ComfyUI Google Photos Loader plugin.

## Table of Contents
1. [Google Photos Login/Logout](#google-photos-loginlogout)
2. [Google Photos Images Loader](#google-photos-images-loader)
3. [Google Photos Album Lister](#google-photos-album-lister)
4. [Google Photos Album Selector](#google-photos-album-selector)
5. [Google Photos Album Loader](#google-photos-album-loader)
6. [Content Filter Node](#content-filter-node)
7. [Date Picker Node](#date-picker-node)
8. [Cache Manager](#cache-manager)

## Google Photos Login/Logout

![Login Node](https://github.com/lazniak/comfyui-google-photos-loader/blob/main/login.png)

This node manages authentication with Google Photos.

**Inputs:**
- `action`: Choose between "NONE", "LOGIN", or "LOGOUT"
- `client_secrets_file`: Path to your client_secrets.json file

**Usage:**
1. Set `action` to "LOGIN" to authenticate.
2. The first time you log in, you'll need to follow the URL provided in the console and grant permissions.
3. Use "LOGOUT" to clear the stored credentials.

## Google Photos Images Loader

![Images Loader Node](https://github.com/lazniak/comfyui-google-photos-loader/blob/main/images.png)

This node loads images from your Google Photos library.

**Inputs:**
- `max_images`: Maximum number of images to load (1-5000)
- `start_from`: Index to start loading from (0-10000)
- `size_option`: Choose from "Original Size", "Scale to Size", "Crop to Size", "Fill to Size"
- `target_size`: Target size for resizing (64-2048)
- `cache_images`: Whether to cache processed images
- `remove_cache`: Whether to clear the cache before loading
- `advanced_logs`: Enable detailed logging
- `client_secrets_file`: Path to your client_secrets.json file
- `positive_custom_filters`: Content filters to include
- `negative_custom_filters`: Content filters to exclude
- `specific_year`, `specific_month`, `specific_day`: Date filters

**Output:**
- `IMAGE`: List of loaded images as tensors

**Usage:**
1. Configure the inputs as needed.
2. Connect the output to other nodes that accept image inputs.

## Google Photos Album Lister

![Album Lister Node](https://github.com/lazniak/comfyui-google-photos-loader/blob/main/lister.png)

This node lists albums from your Google Photos library.

**Inputs:**
- `client_secrets_file`: Path to your client_secrets.json file
- `print_log`: Whether to print logs to console

**Output:**
- `album_list`: String containing list of albums

**Usage:**
1. Run this node to get a list of your Google Photos albums.
2. Use the output with the Album Selector node.

## Google Photos Album Selector

![Album Selector Node](https://github.com/lazniak/comfyui-google-photos-loader/blob/main/selector.png)

This node allows you to select a specific album from the list provided by the Album Lister.

**Inputs:**
- `selected_album`: Choose from the list of albums

**Output:**
- `album_id`: ID of the selected album

**Usage:**
1. Connect the output of the Album Lister to this node.
2. Select an album from the dropdown.
3. Use the output album_id with the Album Loader.

## Google Photos Album Loader

![Album Loader Node](https://github.com/lazniak/comfyui-google-photos-loader/blob/main/album.png)

This node loads images from a specific Google Photos album.

**Inputs:**
- `album_id`: ID of the album to load (use with Album Selector)
- `max_images`: Maximum number of images to load
- `size_option`: Choose from "Original Size", "Scale to Size", "Crop to Size", "Fill to Size"
- `target_size`: Target size for resizing
- `cache_images`: Whether to cache processed images
- `client_secrets_file`: Path to your client_secrets.json file

**Output:**
- `IMAGE`: List of loaded images as tensors

**Usage:**
1. Connect the Album Selector's output to the `album_id` input.
2. Configure other inputs as needed.
3. Connect the output to other nodes that accept image inputs.

## Content Filter Node

![Content Filter Node](https://github.com/lazniak/comfyui-google-photos-loader/blob/main/content.png)

This node creates a filter for content categories in Google Photos.

**Inputs:**
- Boolean inputs for various content categories (e.g., LANDSCAPES, SELFIES, PETS, etc.)

**Output:**
- `CONTENT_FILTER`: A filter object to use with the Images Loader or Album Loader

**Usage:**
1. Select the content categories you want to include.
2. Connect the output to the `positive_custom_filters` or `negative_custom_filters` input of an Images Loader or Album Loader node.

## Date Picker Node

![Date Picker Node](https://github.com/lazniak/comfyui-google-photos-loader/blob/main/date.png)

This node allows you to select a specific date for filtering images.

**Inputs:**
- `year`: Year (1900-2100)
- `month`: Month (1-12)
- `day`: Day (1-31)

**Output:**
- `STRING`: Formatted date string

**Usage:**
1. Set the desired year, month, and day.
2. Use the output with the Images Loader or Album Loader nodes for date filtering.

## Cache Manager

![Cache Manager Node](https://github.com/lazniak/comfyui-google-photos-loader/blob/main/cache.png)

This node manages the image cache for the plugin.

**Inputs:**
- `max_cache_size_mb`: Maximum cache size in MB (200-100000)
- `clear_cache`: Whether to clear the entire cache

**Usage:**
1. Set the maximum cache size as needed.
2. Set `clear_cache` to True if you want to clear the entire cache.
3. Run this node periodically to manage cache size.

Remember to authenticate using the Login/Logout node before using any other nodes. Always respect Google's terms of service and API usage limits when using this plugin.

## Additional Resources

- For installation instructions, see the [Installation Guide](2-Installation).
- For configuration details, refer to the [Configuration Guide](3-Configuration).
- If you encounter any issues, please check our [GitHub Issues](https://github.com/lazniak/comfyui-google-photos-loader/issues) page or open a new issue.