## Getting started using Docker

### Server Side
1. Create a new folder in your home lab environment and move into the newly created directory.
```
mkdir elysian
cd elysian
```
2. Create a `.env` file with a long randomly generated string which will be your API key. You can also refer the [.env.example](https://github.com/Aadityajoshi151/Elysian/blob/main/.env.example) file for this.
```
API_KEY=<a-random-long-string-goes-here>
```
3. Create a `docker-compose.yaml` file with the following content:
```
version: '3.9'
services:
    Elysian:
        container_name: Elysian
        image: aadityajoshi151/elysian:latest
        volumes:
            - ./data:/Elysian/src/data
        env_file:
            - '.env'
        ports:
            - '6161:6161'
```
4. Up the container using `docker compose up -d`

### Browser Side
> [!NOTE]
> Currently, Elysian is only avaible for Chrome/Brave. Firefox extension is coming soon. Once both extensions are created, they will be eventually made available on their respective browser's marketplace.
1. Download and extract the extension's zip file from the [releases](https://github.com/Aadityajoshi151/Elysian-Extension/releases) section of Elysian extension repository.

2. Open the Chrome/Brave browser and go to the installed extensions page.
3. Turn on the developer mode.
4. Click on _Load Unpacked Extension_ and select the extracted folder. You will be redirected to the _Add/Update Server Details_ page.
5. Enter the URL of your server (without trailing /) and the API key you used while setting up Elysian on server side.
> [!TIP]
> Elysian notifies you about CRUD/Import/Export operations via browser notifications. It is recomended to allow the browser to show notifications at this point.
6. Upon saving the credentials, you will be asked to export the browser's bookmarks to Elysian server. Once exported, any operation (Create, Re-order, Update, Delete) that you do on the browser's bookmarks, will be updated on Elysian server.

At this point, you can head over to `http://<your-server-ip>:6161` to see the bookmarks present on Elysian