# Task Master Pro

Welcome to Task Master Pro, a comprehensive Java application designed to manage tasks efficiently. This project is developed and maintained by DevOps Shack, a YouTube channel dedicated to DevOps tutorials and best practices.

## Table of Contents
- [Introduction](#introduction)
- [Features](#features)
- [Installation](#installation)
- [Usage](#usage)
- [Contributing](#contributing)
- [License](#license)
- [Contact](#contact)

## Introduction

Task Master Pro is a task management application built using Java. It provides a robust set of features to help users create, manage, and track tasks. This project aims to demonstrate best practices in Java development, including project structure, coding standards, and documentation.

## Features

- Create, update, and delete tasks
- Mark tasks as complete or incomplete
- User authentication and authorization

## Installation

### Prerequisites

- Java Development Kit (JDK) 17 or later
- Apache Maven 3.6.0 or later
- A database (H2)

### Steps

1. Clone the repository:

    ```sh
    git clone https://github.com/jaiswaladi246/Task-Master-Pro.git
    cd Task-Master-Pro
    ```

2. Configure the database:

    Update the `application.properties` file with your database configuration.

3. Build the project:

    ```sh
    mvn clean install
    ```

4. Run the application:

    ```sh
    mvn spring-boot:run
    ```

## Usage

Once the application is running, you can access it at `http://localhost:8080`. You can use the web interface to manage your tasks.

### Endpoints

- `/tasks` - View and manage tasks
- `/tasks/{id}` - View, update, or delete a specific task
- `/login` - User login
- `/register` - User registration

## Contributing

We welcome contributions to improve Task Master Pro. If you have a feature request, bug report, or improvement suggestion, please open an issue or submit a pull request.

### Steps to Contribute

1. Fork the repository
2. Create a new branch (`git checkout -b feature-branch`)
3. Make your changes
4. Commit your changes (`git commit -m 'Add some feature'`)
5. Push to the branch (`git push origin feature-branch`)
6. Open a pull request

## License

This project is licensed under the MIT License. See the [LICENSE](LICENSE) file for more details.

## Contact

For any questions or inquiries, please reach out to us at [DevOps Shack](https://www.youtube.com/@devopsshack/videos)

Happy coding!

## Monitoring Implementation Using Prometheus and Grafana

Hire 2 EC2 servers (1. webapp 2. monitoring)

### On webserver
1. Clone repo
2. install java and maven
3. run the project
4. install node exporter
5. run it in bg
### On monitoring server
1. update the server 
2.install prometheus
3. Add this scrape rule in prometheus.yml
' Load rules once and periodically evaluate them according to the global 'evaluation_interval'.
rule_files:
  # - "first_rules.yml"
  # - "second_rules.yml"

# A scrape configuration containing exactly one endpoint to scrape:
# Here it's Prometheus itself.
scrape_configs:
  # The job name is added as a label `job=<job_name>` to any timeseries scraped from this config.
  - job_name: "prometheus"
    static_configs:
      - targets: ["3.111.39.105:9090"] #the ip of prometheus server(monitoring server)
       # The label name is added as a label `label_name=<label_value>` to any timeseries scraped from this config.
        labels:
          app: "prometheus"

  - job_name: "node exporter"
    static_configs:
      - targets: ["13.201.193.86:9100"] # webserver ip
    scrape_native_histograms: true

  - job_name: 'blackbox'
    metrics_path: /probe
    params:
      module: [http_2xx]  # Look for a HTTP 200 response.
    static_configs:
      - targets:
        - https://github.com/chauhanvishal365/Task-Master-Pro.git    # Target to probe with http.
        - http://13.201.193.86:8080 # Target to probe with http on port 8080.
    relabel_configs:
      - source_labels: [__address__]
        target_label: __param_target
      - source_labels: [__param_target]
        target_label: instance
      - target_label: __address__
        replacement: 127.0.0.1:9115  # The blackbox exporter's real hostname:port.
  - job_name: 'blackbox_exporter'  # collect blackbox exporter's operational metrics.
    static_configs:
      - targets: ['3.111.39.105:9115']) # 
'
4. run prometheus in bg
5. install black box exporter and run it in bg
6. install grafana and open it on browser
7. install plugins and connect the prometheus as data source
