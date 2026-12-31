![Logo](repo/logo-ed.png)

The Ediacaran application is designed using a modular architecture
approach, meaning it is built as a collection of smaller, self-contained
components (modules). Each module represents a distinct domain of the
system and can evolve independently without disrupting the whole
application.

The modular structure of the Ediacaran application allows fine-grained
control over how each module accesses data, external connections, and
execution resources. For example, the storage module can enforce strict
access rules so that only authorized modules (like processing) can read
or write data, while external-facing modules (like ingestion or
visualization) have limited permissions. This reduces the attack
surface, helps prevent unauthorized access, and enables better
enforcement of security policies such as authentication, authorization,
and data isolation.

## Installation

Clone the repository:

``` bash
git clone https://github.com/ediacaranlabs/ediacaran.git
```

Copy the server directory to the /etc directory:
``` bash
sudo mv ./ediacaran /etc
```

Create the ediacaran system user:
``` bash
sudo adduser --system --no-create-home --shell /usr/sbin/nologin ediacaran
```

Create the ediacaran system group:
``` bash
addgroup --system ediacaran
```

Change the ownership of the /etc/ediacaran directory to the ediacaran user:
``` bash
sudo chown ediacaran:ediacaran -R /etc/ediacaran
```

Copy the systemd service file to the system services directory:

``` bash
sudo cp /etc/ediacaran/service/ediacaran.service /etc/systemd/system/ediacaran.service
```

Reload systemd, enable the service to start automatically at boot, and
start it:

``` bash
sudo systemctl daemon-reload
sudo systemctl enable ediacaran.service
sudo systemctl start ediacaran.service
```

## Accessing the application

Open your browser and navigate to:

``` text
http://<your-host>:9090/plugins/ediacaran/front/admin
```

**Default credentials**

-   **Username:** `admin`
-   **Password:** `admin`

> **Security notice:** Change the default password immediately after the
> first login. Do not expose the application publicly while default
> credentials are still enabled.
