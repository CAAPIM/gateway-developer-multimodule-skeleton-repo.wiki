## Multi-Module Repository
This section requires the exact setup as the Single Module, however with a different repository.
### Preparing a repository for exporting policies
1. Begin by downloading the [Gateway Developer Skeleton Repository (Multi-Module)](https://github.com/CAAPIM/gateway-developer-multimodule-skeleton-repo)

The skeleton repository contains all the essential files to begin using the plugin. The main components of this repository are the gradle files, they are configured to use the plugin. The docker-compose file serves as a testing container for any local changes. 

2. Open this project in IntelliJ IDEA (Any text editor will work, but terminal use is required) by selecting the `build.gradle` file from the repository.
    1. Select it using "Open as project".
    2. Select the option to use gradle auto-import
    3. Select to use default gradle wrapper

3. Open your `settings.gradle` file and change the property `rootProject.name` to any name of your choice.
```groovy
rootProject.name = '<project.name>'
```

4. Open `build.gradle` and change the gateway access properties.
   - Change the url to _https://your-gateway-ip:8443/restman_ in `GatewayConnection` field
    ```groovy
    GatewayConnection {
        url = 'https://localhost:8443/restman'
    }
    ```
   - Change the folder path in `folderPath` under `GatewayExportConfig`
    ```groovy
    GatewayExportConfig {
        folderPath = '/<project-folder>'
    }
    ```

5. Create 3 separate modules in the base directory. Each module will be a separate set of policies that required for export. So let's begin by creating a module.
    1. Create a folder `TestFolder1`
    2. Add a `build.gradle` with the following content.
    ```groovy
    GatewayExportConfig {
        folderPath = '/TestFolder1'
    }
    ```
    3. Add a `settings.gradle` with the following content.
    ```groovy
    rootProject.name = 'TestFolder1'
    ```
    4. Repeat the process for `TestFolder2` and `TestFolder3`
    5. Open up `settings.gradle` in the base directory and add `'TestFolder1', 'TestFolder2', 'TestFolder3'` in `include`.
    ```groovy
    include 'deployment'
    ```

6. Execute the `export` task
7. Verify the contents of each module.

After the export task has been completed. Browse the `src` folder. The `config` folder should consist of all Gateway configurations such as services, encasses, policy-backed services, JDBC connections and any other entities specified in [Developer Plugin Wiki](https://github.com/CAAPIM/gateway-developer-plugin/wiki/Gateway-Developer-Plugin)
### Configuring Environment Variables
All environment variables for a local deployment are located in the `docker-compose.yml` file.  
1. Replace `<project.name>` in `docker-compose.yml`
```yaml
volumes:
- /opt/SecureSpan/Gateway/node/default/etc/bootstrap/services/restman
- ./build/gateway/<project.name>-1.0.0.gw7:/opt/docker/rc.d/deployment.gw7
```
2. Provide the required environment variables. For the example, the environment properties below are needed.
```yaml
ENV.CONTEXT_VARIABLE_PROPERTY.BackgroundEnvironmentService.color: "blue"
ENV.JDBC_CONNECTION.Mysql: |-
        driverClass: com.mysql.jdbc.Driver
        jdbcUrl: jdbc:mysql://mysql-server:3306
        user: test
        password: password
        minimumPoolSize: 3
        maximumPoolSize: 15
        properties:
          EnableCancelTimeout: 'true'
```

### Building and Booting
**IntelliJ Instruction**
1. Open up the gradle project on the right side of the screen
2. Select your root project and execute `clean` and `build` under the `build` module

**Terminal + Text Editor**
1. Execute the following command in your base directory of repository.
```console
$ ./gradlew clean build
```

**Docker**
1. Boot up a Docker Gateway
    1. Execute the following command in your base directory of the repository.
    ```console
    $ docker-compose up --force-recreate
    ```
### Adding a Bundle Dependency
