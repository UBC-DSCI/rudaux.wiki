
# Testing

This is a living document which details some of the testing infrastructure that is
currently live (Summer 2020).

## Live Jupyterhubs

These live hubs for testing are currently hosted on EC2 instances on AWS. If you need an account, please ping James Yoo on the UBC Statistics Slack workspace or contact him via [email](mailto:jyoo980@gmail.com)

## Hub with LTI Authentication

You _need_ to go through Canvas in order to access this hub. Use the link provided below

Infrastructure URL: https://canvas.instructure.com/courses/2039048 **(use this to login)**

Hub URL: http://35.183.155.80



Note that you cannot directly log in via the URL above; you'll have to go through Canvas in order to authenticate and log into the server. You can do so with the link to Infrastructure provided above

### Installed packages
* [nbgitpuller](https://github.com/jupyterhub/nbgitpuller)

## Grading hub (nbgrader installed)

Hub URL: http://35.183.133.187

### Installed packages/extensions
* [nbgrader](https://nbgrader.readthedocs.io/en/stable/)
  * assignment list
  * formgrader
  * create assignemnt
  * validate