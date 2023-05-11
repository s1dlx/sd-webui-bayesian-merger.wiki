Here are some common problems. If the listed solutions do not work, please open a new issue.

## `AttributeError: module 'clip' has no attribute 'load'`

For some reason you do not have the correct dependencies installed. Follow these steps:

1. open a terminal window and go to webui repository
2. activate webui venv
3. launch webui in api mode
4. open a second terminal window and go again to webui repository
5. activate webui venv
6. go to extensions/sd-webui-bayesian-merger folder
7. python3 -m pip install -r requirements.txt
