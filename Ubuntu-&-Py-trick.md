## Virtualenv
* Activate: command line, `workon virtualenv_name`
* Deactivate: command line, `deactivate`

## sublime text 3
* Call command palette: menu bar/view/console; ctrl+shift+p
* Enable python+virtualenv build system: menu bar/tool/build system/**python+virtualenv**
* Virtualenv: ctrl+shif+p, search **Virtualenv: Activate**, **Virtualenv: Deactivate**,etc
* Disable sublime linter: ctrl+shif+p, search **Anaconda:Disable linter on this file**

## gcloud sdk
* Show configure <br>
`gcloud auth list` <br>
`gcloud config list` <br>
* Make configure <br>
`gcloud config set compute/zone us-west1-b` <br>
`gcloud config set project project_name` <br>
`gcloud auth activate-service-account [ACCOUNT_NAME] --key-file=KEY_FILE_PATH` <br>
`gcloud auth login` <br>
* Transfer file <br>
`gcloud compute scp local_path instance_name:target_path` <br>
`gcloud compute scp --recurse instance_name:file_path local_path` <br>
* Start stop and login <br>
`gcloud compute instances start instance_name` <br>
`gcloud compute instances stop instance_name` <br>
`gcloud compute ssh user_name@instance_name` <br>

## Pi <br>
* CSI camera, to use with cv2, `sudo modprobe bcm2835-v4l2`