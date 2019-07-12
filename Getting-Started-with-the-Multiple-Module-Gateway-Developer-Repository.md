### Table of Contents

* [Preparing a repository for exporting policies](#a-preparing-a-repository-for-exporting-policies)
* [Exporting](#b-exporting)
* [Configuring Environment Variables](#c-configuring-environment-variables)
* [Building and Booting](#d-building-and-booting)
* [Adding a bundle dependency](#e-adding-a-bundle-dependency)

<br/>

The steps to create a multi-module developer repository are very similar to the steps in creating a single-module developer repository, with the exception of two additions: configuring environment variables and adding bundle dependencies.

Follow the steps below to configure the multi-module repository:

### (A) Preparing a repository for exporting policies
This skeleton repository contains all the essential files to get started with the plugin. The main components of the repository are gradle files which are configured to use the plugin. The `docker-compose.yml` is used to deploy a test Gateway container for any local changes.

1. Open _settings.gradle_ in `root directory/` and change the property `rootProject.name` to the project name of your choice.

    ```groovy
    rootProject.name = '<project name>'
    ```

1.  Open and configure _build.gradle_ based on if you are using Windows or Linux & Mac.

    1. Windows

        ```groovy
        GatewayConnection {
            url = 'https://<gateway ip>:18443/restman'
        }
        ```

        In our case, we will be using our existing Gateway container's IP from `demo-gateway` to replace _\<gateway ip>_. If you are using a Windows machine, you have to use your docker machine IP and can retrieve it using the following command:

        ```console
        $ docker-machine ip
        ```

    1. Linux & Mac

        ```groovy
        GatewayConnection {
            url = 'https://localhost:18443/restman'
        }
        ```

1. Create 3 separate modules in the `root directory/` directory. Each module will be a separate set of policies that are required for export.

    1. Create a folder `TestFolder1` in the `root directory/`

    2. Add a _build.gradle_ file with the following content:

        ```groovy
        GatewayExportConfig {
            folderPath = '/TestFolder1'
        }
        ```

    3. Add a _settings.gradle_ file with the following content:

        ```groovy
        rootProject.name = 'TestFolder1'
        ```

    4. Repeat the steps 1-3 for a new folder `TestFolder2`

    5. Open up `settings.gradle` in the `root directory/` directory and add `'TestFolder1', 'TestFolder2'` in `include`.
    
        ```groovy
        include 'deployment', 'TestFolder1', 'TestFolder2'
        ```

<br/>

### (B) Exporting

Execute the following command in `root directory/` to export your Gateway configurations:
    
```console
$ ./gradlew export
```

After the export task has been completed, browse `root directory/src/`. The `config/` folder should now consist of all the exported Gateway configurations; such as services, encasses, policy-backed services, JDBC connections and any other entities specified in [Developer Plugin Wiki](https://github.com/CAAPIM/gateway-developer-plugin/wiki/Gateway-Developer-Plugin).

<br/>

### (C) Configuring Environment Variables

All environment variables for a local deployment are located in `docker-compose.yml`.

1. Provide the required environment variables. For the example, the environment property below are needed to configure a colour for a service.

    ```yaml
    ENV.CONTEXT_VARIABLE_PROPERTY.BackgroundEnvironmentService.color: "red"
    ```

<br/>

### (D) Building and Booting

**Deployment**

In order to collect all these modules you have to list off what to bundle together in the `build.gradle` file under `root directory/deployment/`
```groovy
dependencies {
    bundle project(':TestFolder1')
    bundle project(':TestFolder2')
}
```

Execute the following command in `root directory/` to use the developer plugin to clean then build a gw7 package:

```console
$ ./gradlew clean build
```

**Docker**

1. Boot up a Docker Gateway

    1. Copy an existing Gateway license as license.xml inside `root directory/docker/`

    1. Execute the following command to deploy your Gateway container:

        ```console
        $ docker-compose up --force-recreate
        ```

    Note:
    `--force-recreate` is not required, but it's useful due to Docker caching the virtual filesystem it creates. When rebuilding the `gw7` package and restarting, sometimes the packages are not updated.

1. Verify the Docker Gateway

    1. Login Policy Manager using default Gateway credentials `admin : password` and IP _\<gateway-ip>_:8443. Verify if the policies and services are created.

    1. Verify the service http://_\<gateway ip>_:8080/background is working in a browser. This is a sample service displaying a background color from a hardcoded value. In this case, it will be blue.

    1. Verify the service http://_\<gateway ip>_:8080/background_environment is working in a browser. This is a sample service displaying a background color from an environment variable. In this case, it will be red.

<br/>

### (E) Adding a Bundle Dependency
The developer plugin can generate bundles that can be used as an internal library. As an example, we will use the bundle generated from `TestFolder1` and use it as a library.
 
1. Execute `clean` and `build`

1. Copy `TestFolder1/build/gateway/bundle/TestFolder1-1.0.0.bundle` into `lib/`

1. In `deployment/build.gradle`, replace `bundle project(':TestFolder1')` with:

    ```groovy
    bundle group: 'TestFolder1', name: 'TestFolder1', version: '1.0.0', ext: 'bundle'
    ```

This is the process of converting a module into a bundle to be used as a library.

1. Execute `gradle clean` and `gradle build`

1. Restart the Gateway

    1. Use `CTRL + C` to exit

    1. Execute the following command to bring the Gateway back up.

    ```console
    $ docker-compose up --force-recreate
    ```

1. Verify the service http://_\<gateway-ip>_:8080/background is working in a browser. 