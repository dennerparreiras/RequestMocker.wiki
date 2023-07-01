# RequestMocker - Comprehensive Wiki

## Introduction

RequestMocker is a versatile tool that is primarily aimed at front-end developers. Its main purpose is to simplify the testing process of HTTP requests by simulating server responses. 

In the fast-paced environment of web development, where agility and efficiency are paramount, RequestMocker can be a powerful ally. It saves developers from the need to set up complex server environments for testing. This not only accelerates development but also enhances the testing quality by offering complete control over server responses.

The key benefits of using RequestMocker include:

- **Efficient Testing**: It allows developers to quickly and efficiently test the resilience of their applications against various server responses.
- **Customizability**: Developers have full control over server responses, providing an opportunity to mimic any server behavior.
- **Convenience**: It provides a graphical user interface, making it easier to manage and visualize your testing setup.
- **Versatility**: It is suitable for any development context that involves interaction with servers via HTTP requests.

## How It Works

At its core, RequestMocker allows developers to spin up a local server with customizable responses to incoming HTTP requests. This section will provide a comprehensive overview of how RequestMocker operates and how to use it effectively.

### Setting Up The Server

When you first open RequestMocker, you are presented with a simple graphical user interface. From here, you can manage the local server, including starting and stopping it, and customizing its responses.

#### Server URL and Port

RequestMocker allows you to set the URL and port for your local server. You can do this by entering the desired values into the URL and port fields. The default values are "localhost" for the URL and "5000" for the port.

#### Server Responses

You can also specify how the server should respond to incoming requests. This is done by providing a response body and a status code for both successful and failed requests. The default values are a 200 status code and an empty response body for successful requests, and a 400 status code and a "Bad Request" response body for failed requests.

#### Server Token

RequestMocker supports token-based authentication for incoming requests. The token can be set in the token field, and incoming requests will need to provide this token in the "Authorization" header to be considered successful.

### Running The Server

Once you have set up the server to your liking, you can start it by clicking the "Start Server" button. While the server is running, it will log incoming requests and the corresponding responses it sends out.

### Viewing Logs

RequestMocker keeps track of all the requests and responses exchanged with the local server. These logs can be accessed directly from the main interface. They provide a complete overview of each interaction, including timestamps, headers, request bodies, and response bodies.

This concludes our comprehensive documentation on the RequestMocker tool. For more detailed instructions or technical support, please visit the "Help & Support" section of our website. If you have any suggestions or feedback, don't hesitate to contact us. We are constantly striving to improve RequestMocker and value your input.


## Configuration

Configuration in RequestMocker is straightforward. This section walks you through the different settings you can adjust to make the tool fit your specific needs.

### Update Server Configuration

While the server is running, you can update the server's configurations like the token, response bodies, and the success and failure status codes. 

#### Update Token

You can update the token by entering the new token into the 'Token' field and clicking the 'Update Token' button. 

#### Update Response Body

To update the response body for successful requests, enter the new response body into the 'Success Response Body' field and click the 'Update Success Response Body' button. Similarly, you can update the response body for failed requests by entering the new response body into the 'Failure Response Body' field and clicking the 'Update Failure Response Body' button.

#### Update Response Status Codes

You can update the status codes for successful and failed requests by entering the new status code into the corresponding field and clicking the 'Update Success/Failure Response Code' button.

### Update Server URL

Updating the server's URL requires you to stop the server, change the URL, and then restart it. This can be done by clicking the 'Stop Server' button, entering the new URL into the 'URL' field, and then clicking the 'Start Server' button.

## Compiling the Project

The project is built using C# and the .NET Core framework, which allows it to be compiled and run on any platform that supports .NET Core.

### Step-by-Step Compilation Guide

Here's a step-by-step guide on how to compile the project:

1. Clone the project from the GitHub repository to your local machine.
2. Navigate to the project directory in your terminal.
3. Run `dotnet restore` to restore the project's dependencies.
4. Run `dotnet build` to compile the project. 
5. The executable will be located in the `/bin/Debug/netcoreapp3.1/` directory.

## Downloading the Executable

If you'd like to download the executable file directly, you can do so from the GitHub repository's "Releases" section. This executable is compiled using the latest codebase and is ready to run on any .NET Core supported platform.

## Contribute

This project is open-source, and we welcome any contributions. Whether it's reporting a bug, suggesting a new feature, or improving documentation, every contribution is valuable to us.

We've only just scratched the surface of what's possible with RequestMocker. There are numerous ways to expand its capabilities and make it an even more powerful tool. But we need your help to do so.

Do you have a brilliant idea on how to enhance RequestMocker? Maybe you've noticed something we could do better? Or perhaps you'd just like to join us on this exciting journey of making HTTP request testing simpler and more efficient?

Join us, and let's shape the future of RequestMocker together.