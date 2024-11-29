This page is a simple translation of the [Japanese Wiki](https://github.com/ShoheiKIMURA389/The-Cryptocurrency-Auto-Trading-Application-bitBuyer-0.8.1.a/wiki/The-bitBuyer-0.8.1.a's-Wiki%EF%BC%88%E6%97%A5%E6%9C%AC%E8%AA%9E%EF%BC%89) into English.<br>
Please note that the content is tailored for a Japanese audience.

# bitBuyer Project (0.8.1.a)
The bitBuyer project is a "cryptocurrency automated trading application development project" that Shohei KIMURA personally launched as a social contribution activity on October 29, 2023. Cryptocurrencies refer to assets such as Bitcoin (BTC) and Ethereum (ETH), and this project, in simple terms, involves developing an application that "automatically trades Bitcoin against the Japanese yen". This project is open-source, meaning anyone can freely access the source code at no cost. Modifications to the source code are permitted within the scope of personal use. Additionally, under the "GPLv3" license, third parties are allowed to redistribute modified versions of the source code. The term "0.8.1.a" in the name of the original version, "bitBuyer 0.8.1.a", signifies that this is the original version and not a revised version created by a third party. Therefore, it does not represent the application's version number. (Currently, the application remains incomplete, so no versioning is being applied.)

## Background of the Project
The bitBuyer project was launched in October 2023 based on the following factors: At that time, there were no applications available for automated cryptocurrency trading (at least none that Shohei KIMURA could find). It is a common practice for cryptocurrency exchanges to provide various APIs (Application Programming Interfaces). Additionally, the emergence of ChatGPT has made it possible for individuals to develop applications quickly. Taking these points into consideration, the project was initiated with the goal of enabling anyone to easily automate cryptocurrency trading.

## The purpose of the project
The bitBuyer project aims to "make it easy for anyone to automate cryptocurrency trading". As part of this goal, the project adopts a policy of including "as many beginner-friendly programming documents as possible" within the source code. This approach considers the recent introduction of mandatory programming courses in Japan's education system. The documentation is designed to ensure that "the source code itself functions as a learning material". Python was chosen as the development language because of its high level of abstraction, making it relatively easy for beginners to understand. This choice was made with educational purposes in mind, even while considering the slight performance impact on the automated trading algorithms executed by the application. The priority remains to achieve the goal of "making it easy for anyone".

## Platform Compatibility
bitBuyer 0.8.1.a is designed to operate on Shohei KIMURA's development environment, macOS. However, this does not exclude compatibility with other platforms such as Windows. As a fundamental development policy, the use of OS-specific features is minimized wherever possible. For components where dependencies cannot be eliminated, these dependencies are explicitly separated. This approach makes it easier for third-party developers to optimize the application for other platforms by significantly reducing the required effort. The main tasks required to ensure or extend compatibility include the following:

* Replacing or repackaging libraries that depend on the ARM architecture of Apple Silicon.
* Modifying AI processing components that utilize the Apple Neural Engine.

The latter, in particular, requires advanced knowledge and skills. For this reason, programming beginners are encouraged to utilize tools like ChatGPT or other generative AI for assistance during the development process.

## Core Features
bitBuyer 0.8.1.a is designed to adopt AI technology in its automated trading algorithm. The primary method involves training AI models through online machine learning functionality, enabling the system to derive optimal trading solutions from training data to execute automated trades. The trained AI models are planned to be included in the GitHub repository, allowing users to download and immediately begin automated trading using these models. As a result, the application will not feature a complex interface like traditional forex trading applications. Additionally, users will not need to navigate through setups filled with technical jargon before starting their trades. Since everything will be pre-configured and pre-trained, even users without prior experience in forex trading can start using the application without stress. However, it is important for users to be aware of the potential risks involved in cryptocurrency trading and the possibility of incurring tax obligations. This awareness remains crucial despite the simplicity of the application's usage.

Another important consideration is that the operation of bitBuyer 0.8.1.a has only been tested with the cryptocurrency exchange "bitFlyer". As a result, compatibility issues may arise when using the application with other exchanges or marketplaces. To achieve a high level of versatility, bitBuyer 0.8.1.a has been designed with reference to the API documentation of other exchanges such as "bitbank", "BitTrade", "Coincheck", and "GMO Coin". It supports various specifications of these exchanges. Additionally, for HTTP API requests, the application accommodates commonly used JSON formats, as well as XML formats and simple URL queries (the HTTP API request execution module is currently under development). The standard authentication method is HMAC-SHA256, with plans to consider additional authentication methods. Furthermore, the application is designed to extract and normalize data from response datasets regardless of the format, ensuring adaptability to a variety of response data. As a result of these measures, the likelihood of compatibility issues with exchanges has been minimized. However, to perform automated trading with exchanges that were not referenced during the application's design, users will need to configure settings in the "Edit Connections" screen based on the specifications described in the respective exchange's API documentation. If there is one notable challenge with bitBuyer 0.8.1.a, it is this configuration step.

## Additional Features
Given the nature of bitBuyer 0.8.1.a as an automated trading application for cryptocurrencies like Bitcoin, it is required to operate continuously, 24/7. To meet this demand, the performance of its AI processing components and other parts, as well as memory usage efficiency, must be optimized to minimize the resource consumption of the user's environment. As part of this consideration, a feature has been implemented to prevent system logs from accumulating beyond a certain limit. For entertainment purposes, bitBuyer 0.8.1.a includes a sidebar on the left side of the screen that displays system logs in real time, showing the current processes in Japanese. While these logs can be used for debugging purposes, their primary function is to enhance the entertainment value of the application. To improve memory efficiency, measures have been taken to ensure that these logs do not accumulate unnecessarily. However, since the AI processing components account for the majority of resource consumption, the current priority is improving the performance of these components.

* Profit Estimation Feature: as part of its entertainment value, bitBuyer 0.8.1.a plans to implement a feature for estimating future profits based on the current trading performance.
* Historical Data CSV Export Functionality: while cryptocurrency exchanges typically provide functionality to generate reports of trading results, bitBuyer 0.8.1.a is designed to connect to multiple exchanges (up to five simultaneously) and perform different trades concurrently. To support this, a feature is planned to compile trading results from each exchange into a single CSV file for export. However, since similar tasks can be accomplished using generative AI tools such as ChatGPT, the implementation priority for this feature is relatively low.

## Current Development Status
bitBuyer 0.8.1.a is currently under development, focusing on the HTTP API request execution module. Completed features are summarized below.

Note: Following a development break from the end of June 2024 to the end of October 2024, efforts are currently focused on enhancing the official website. Development will resume once this is completed ([latest update](https://coin-clash-lab.com/2024/11/20/%E3%81%8A%E7%9F%A5%E3%82%89%E3%81%9B-%E3%83%97%E3%83%AD%E3%82%B8%E3%82%A7%E3%82%AF%E3%83%88%E5%8F%B2-%E6%9B%B4%E6%96%B0-%E4%BB%8A%E5%BE%8C-%E3%81%A4%E3%81%84%E3%81%A6)).

* Overall GUI (Graphical User Interface).
* System log display functionality.
* System log truncation functionality as needed.
* System log deletion functionality as needed.
* Data extraction and normalization functionality from response data (over 1,400 lines).
* GUI for the "Edit Connections" screen corresponding to the above functionalities.
* AES encryption functionality for API keys and API secrets.

The following are the planned developments:

1. Updating the GUI for the "Edit Connections" screen to align with the HTTP API request execution function.
1. Periodic key rotation functionality for encryption.
1. AI processing components (detailed development flow to be discussed further with ChatGPT).
1. GUI for monitoring the engine's (automated trading algorithm) operational status.
1. Profit estimation functionality.
1. Historical data CSV export functionality.

Development plans will be added or modified as progress is made.

## Preferences
Shohei KIMURA enjoys writing efficient code that avoids redundant processing to the greatest extent possible while taking pleasure in the increasing line count of a single main module. As such, there are no plans to split this main module into multiple modules (monolithic architecture). Consequently, the original version (0.8.1.a) is composed solely of a single main module. However, simply splitting it into multiple modules and redistributing it as a revised version (modularized) is permitted.

In Python, it is common practice to use snake_case for function names. However, Shohei KIMURA prefers not to follow this convention and instead uses UpperCamelCase for both function names and variable names. While this contradicts the project's educational goal of providing value through best practices, Shohei KIMURA's personal preference takes precedence in this regard. Therefore, merely modifying the naming convention and redistributing it as a revised version is also permitted.

## Would you consider making a donation?
This project is a completely open-source initiative, free of any commercial activities, including affiliate marketing. As a result, the developer, Shohei KIMURA, is pursuing this project solely as a social contribution activity. If you choose to make a donation, it would serve as a tremendous source of motivation.

Even a small gesture would mean a lot. Would you like to support this project in your own way?<br>
[You can find the donation page here](https://www.paypal.com/ncp/payment/94AVNEYF53NCA).