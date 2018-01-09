Docker, by it's nature, is a volatile system. As containers are created and destroyed so is the data that is stored on them. This means that if you take down your ProboCI container, there is a good chance that anything you had on there in terms of custom configurations, data files uploaded, database references to existing builds and other valuable data will be lost. By making this data persistent, it will survive the volatile nature of Docker and give you a good upgrade path toward future releases of ProboCI and the ProboCI Open Source Docker Container.

Disclaimer: Because this project is still relatively young, it is possible that things may be introduced that will break backward compatibility, but these are being approached carefully and with great conservatism as to not break anything that is already working without having a viable replacement and upgrade path.

In your docker-container.yml file you will want to mount a directory to contain your database, data file, and assets (if you are not storing on AmazonS3). Mine looks something like this:

```yaml
volumes:
  -  /var/run/docker.sock:/var/run/docker.sock  
  - ./probo-data:/opt/probo/data
```

As it stands, there are four areas which need to be made persistent within Probo. This includes the container manager database file, the asset receiver files, the asset receiver database of file, and the storage directory for loom data files. I currently have these configured in my docker-container.yml file as:

```yaml
environment:
  PROBO_LOGGING_DIR: /opt/probo/data/logs
  PROBO_DATA_DIRECTORY: /opt/probo/data/database/container-manager-data
  ASSET_RECEIVER_DATABASE_DIRECTORY: /opt/probo/data/databases/asset-receiver
  FILE_DATA_DIRECTORY: /opt/probo/probo-asset-receiver/files
  STORAGE_DATA_DIR: /opt/probo/data/data/loom
```

In this way as your ProboCI container is stopped, started or rebuilt, the data it needs will persist and be available when the container resumes operation. Overtime, this document will change to reflect future configuration changes and persistent variables and locations.