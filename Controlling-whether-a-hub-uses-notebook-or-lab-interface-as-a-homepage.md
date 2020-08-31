In the jupyterhub_config.py file that can be accessed from /opt/tljh/config/jupyterhub_config.d/jupyterhub_config.py:

edit the file using any method, then go to the line that contains `c.Spawner.default_url =`, change the value to `c.Spawner.default_url = '/lab'` or `c.Spawner.default_url = '/notebook'`, according to which version you want.