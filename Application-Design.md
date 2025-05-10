# Website Server

The hypatiacatalog.com website server is designed from four networked Docker containers hosted on an Amazon Web Services (AWS) virtual machine (VM). Using module containers for each of the four sub-applications was chosen initially to solve the problem of getting what was working on my computer to work on the server. The uniformity of the container environments solves the problem of setting up each environment on any host system; the containers are the same on Linux, Mac, and Windows development machines. For more on these design choices, see our paper [[PASP](https://iopscience.iop.org/article/10.1088/1538-3873/ad917d), [arXiv](https://arxiv.org/abs/2411.13308)] Database Design for SpExoDisks: A Database & Web Portal for Spectra of Exoplanet-Forming Disks, for our sibling database [spexodisks.com](https://spexodisks.com).

While the exact structure and networking of the HypatiaCatalog containers are controlled with the Docker compose commands, the [.env](https://github.com/HypatiaOrg/HySite/blob/main/example.env) file configuration, and the Docker [compose.yaml](https://github.com/HypatiaOrg/HySite/blob/main/compose.yaml), a schematic representation is shown below. 

Four Docker containers are working in concert for the Hypatia Server
* NGINX **Web Server** routing URL traffic and serving files
* Web2py **Frontend** with HTML and JavaScript files of the HypatiaCalatog's user interface and user setting storage.
* The Python Django **API** that fetches Database Queries from a custom URL pattern
* The MongoDB **Database** that houses the indexes, Hypatia data, providing fast search, retrieval, and calculations.

Aside from the Docker containers with one running application per container, we also have several shared file systems called Volumes in Docker. These allow us to share files and have persistent storage between container builds/upgrades. While we use several volumes in the compose.ymal file, we only show one in the Figure below, where we store the **User Settings** that save the state of the plots and data table at [hypatiacatalog.com/hypatia/default/launch](https://hypatiacatalog.com/hypatia/default/launch). There is also **Persistent Storage** on the file system of the AWS VM used to house the raw files for our MongoDB database.

While each container is modulized only to run a single piece of software, they are networked together to create the HypatiaCatalog website as a whole application. Specific ports are configured for inter-container communication. Outside ports on the AWS server pass https (port 443) and http (port 80) communication, as well as a port for SSH connections and an interface with the MongoDB database container for data upload from our processing pipeline.  

![image](https://github.com/user-attachments/assets/05168668-2dc0-4c1d-9ade-f2bf341a1944)
