## New Features

- **Product Information Service**: A new service was created to provide information about the application's products via REST. It can be accessed at [http://pixelplace.site/public/api/products](http://pixelplace.site/public/api/products).

- **Consumed External APIs**: 
  - The application now consumes two external REST services:
    - **MARVEL API**: Fetches character information from the public MARVEL API.
    - **Plant Products API**: Retrieves product information related to plants.

- **Dependency Inversion Implementation**: Dependency inversion has been implemented in two concrete classes:
  - For uploading images locally.
  - For uploading images to Google Cloud Platform (GCP).

- **Dockerization and Deployment**: The application has been dockerized and deployed in a Docker container on Google Cloud Platform (GCP).


## Class Diagram Updated

<div align = "center">
<img src = "https://i.imgur.com/fS0MpWV.png"/> 
</div>

## SOA of the Project

<div align = "center">
<img src = "https://i.imgur.com/A9N3VDV.png"/> 
</div>

## SOA specified of the Project

<div align = "center">
<img src = "https://i.imgur.com/QsvAQzQ.png"/> 
</div>
