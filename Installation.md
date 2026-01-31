# Installation

Getting started with the `bybit-go` library is quick and easy. You can install it using the `go get` command.

## Prerequisites

*   Go 1.18 or later

## Installation Steps

1.  **Install the package**

    Open your terminal and run the following command:

    ```shell
    go get github.com/tigusigalpa/bybit-go
    ```

2.  **Import the library**

    In your Go code, import the library as follows:

    ```go
    import bybit "github.com/tigusigalpa/bybit-go"
    ```

## Manual Installation

Alternatively, you can add the library to your `go.mod` file manually.

1.  **Add the requirement**

    Add the following line to your `go.mod` file:

    ```go
    require github.com/tigusigalpa/bybit-go v1.1.16
    ```

2.  **Tidy your modules**

    Run the following command to download and install the new dependency:

    ```shell
    go mod tidy
    ```

## Next Steps

Now that you have installed the library, you are ready to configure the client. Please proceed to the **[Configuration](https://github.com/tigusigalpa/bybit-go/wiki/Configuration)** page.
