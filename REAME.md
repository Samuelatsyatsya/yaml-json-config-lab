## YAML and JSON Configuration for an Application

## Objective

The objective of this lab was to learn how to construct well formed configuration files using **YAML** and **JSON** syntax. This included creating a YAML configuration file for a sample web application, validating it, and converting it into JSON format.

## Tools and Requirements

* Visual Studio Code (text editor)
* Basic understanding of indentation and data structures
* Online YAML validator
* Online YAML to JSON converter

## Overview

YAML and JSON are commonly used formats in cloud computing and DevOps for defining application settings, infrastructure configurations, and data exchange. This lab focused on creating a structured configuration file that defines application, server, and database settings.

## Procedure

### Step 1: Create the YAML Configuration File

A new file named `app-config.yaml` was created using a text editor. The configuration was structured into three main sections: application, server, and database.

### Step 2: Define Application Settings

The application section includes the application name, version, and environment. Indentation was used to indicate that these values belong to the application block.

### Step 3: Define Server Settings

The server section defines the host address and port number that the application listens on.

### Step 4: Define Database Settings

The database section includes the database engine, host, port, username, and password required for the application to connect to the database.

![alt text](yml_screenshot.png)

### Step 5: Validate the YAML File

The YAML file was validated using an online YAML validator to ensure correct syntax and indentation. No errors were found.
![alt text](yml_VALIDATOR_screenshot.png)


### Step 6: Convert YAML to JSON

The validated YAML file was converted into JSON format using an online converter. The JSON file retained the same structure and values as the YAML file.

![alt text](yml_to_json_screenshot.png)

## Results

The YAML configuration file was successfully created and validated. The file accurately represents the structure and parameters of a web application configuration. The YAML file was also successfully converted into a valid JSON file with the same data structure.

## Conclusion

This lab demonstrated how to create, validate, and convert configuration files using YAML and JSON. Understanding these formats will be important  for working with cloud platforms, DevOps tools, and modern applications. YAML provides readability for configuration files, while JSON is widely used for data exchange between systems.

## Lessons Learned

* Proper indentation is critical in YAML files
* JSON has stricter syntax rules than YAML
* Validation helps prevent configuration errors before deployment
* YAML and JSON can represent the same data using different formats
