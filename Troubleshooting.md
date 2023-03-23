### Snakemake job terminates with error.
SSH into the API VM, and look at the log and pod description. Usually the log tells the cause of the error.

`kubectl describe pod [POD ID]`
`kubectl logs [POD ID]`

One error that I struggled with resolving was that after updating a docker image by installing additional packages or modifying the Dockerfile, it appeared that the Snakemake job pod created was referencing an older version of the docker image. This was found after the job kept failing with missing library error when the updated image had the library installed.

Turns out, when a Snakemake job is deployed on Kubernetes, the Kubernetes pod that is created uses older docker image if the image of the identical tag as already been downloaded. 

This happens when a docker image with a tag other than "latest" is used. **If the "latest" is used, Kubernetes will pull the docker image every time a pod is created, but if another tag is used, a previously downloaded image could be used.** ([reference](https://stackoverflow.com/questions/33112789/how-do-i-force-kubernetes-to-re-pull-an-image)).

Kubernetes has a garbage collection program that removes unused docker images depending on the size and the date it was downloaded ([reference](https://stackoverflow.com/questions/60934272/kubernetes-cant-delete-docker-images-from-other-nodes)), but I couldn't find any way to force remove the docker images so that the cluster would pull the latest one.

To get around this, there are two options:
1. Always use "latest" docker image.
2. Create a new image with new tag every time the image gets updated.

For now, we have two separate repositories that contains a docker image for the cluster to use: [orcestra-snakemake-legacy](https://hub.docker.com/repository/docker/minorunakano/orcestra-snakemake-legacy) and [orcestra-snakemake](https://hub.docker.com/repository/docker/minorunakano/orcestra-snakemake). The "latest" image of each repository can be used to run a Snakemake pipeline depending on the pipeline type.

**orcestra-snakemake-legacy** contains a docker image with all the libraries needed to process PSets, ToxicoSets, Radioset and XevaSet (XevaSet is currently not working) that were previously on Pachyderm. The R version is 4.1.3, and the Bioconductor packages are all on version 3.14.

**orcestra-snakemake** image is intended to be used for the pipelines moving forward with the latest R version and Bioconductor packages (new PharmacoGx).

