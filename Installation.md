# Installation

## Prerequisites

- ComfyUI installed and working
- Python 3.7 or higher
- pip package manager

## Step-by-step Installation

1. Clone the repository into your ComfyUI custom_nodes directory:

   ```
   cd /path/to/ComfyUI/custom_nodes
   git clone https://github.com/lazniak/comfyui-google-photos-loader.git
   ```

2. Install the required dependencies:

   ```
   cd comfyui-google-photos-loader
   pip install -r requirements.txt
   ```

   The `requirements.txt` file includes the following dependencies [requirements.txt](requirements.txt):
   - aiohttp>=3.7.4
   - google-auth-oauthlib>=0.4.1
   - google-auth>=1.30.0
   - Pillow>=8.0.0
   - torch>=1.7.0
   - termcolor>=1.1.0
   - numpy>=1.19.0

3. Restart ComfyUI to load the new plugin.

## Verifying Installation

After restarting ComfyUI, you should see new nodes available in the node browser:

- Google Photos Images Loader
- Google Photos Album Loader
- Google Photos Album Lister
- Google Photos Album Selector
- Content Filter Node
- Date Picker Node
- Cache Manager
- Login/Logout Node

If you don't see these nodes, check the ComfyUI console for any error messages.

## Troubleshooting

If you encounter any issues during installation, please check the following:

1. Ensure all prerequisites are met.
2. Verify that the plugin files are in the correct directory.
3. Check that all dependencies were installed correctly.
4. Look for any error messages in the ComfyUI console.

For more detailed troubleshooting, see the [Troubleshooting](Troubleshooting) page.