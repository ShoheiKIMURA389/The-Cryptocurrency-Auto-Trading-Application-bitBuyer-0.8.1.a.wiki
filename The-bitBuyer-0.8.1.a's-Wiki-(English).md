This page is a simple translation of the [Japanese Wiki](https://github.com/ShoheiKIMURA389/The-Cryptocurrency-Auto-Trading-Application-bitBuyer-0.8.1.a/wiki/The-bitBuyer-0.8.1.a's-Wiki%EF%BC%88%E6%97%A5%E6%9C%AC%E8%AA%9E%EF%BC%89) into English.<br>
Please note that the content is tailored for a Japanese audience.

# bitBuyer Project (0.8.1.a)
The "bitBuyer Project" is a cryptocurrency auto-trading application development initiative personally started by [Shohei KIMURA](https://share.evernote.com/note/13987e43-d704-0046-8e37-595bdb942672) on October 29, 2023, as a social contribution activity. Cryptocurrencies refer to digital assets such as Bitcoin (BTC) and Ethereum (ETH). In essence, this project aims to develop an application that enables automatic trading between Bitcoin and Japanese Yen. This project is open source, allowing anyone to freely access the source code at no cost. Individuals are permitted to modify the source code for personal use, and under the GPLv3 license, third parties are also allowed to distribute modified versions of the code. The name "bitBuyer 0.8.1.a" signifies that this is the original version, as opposed to a revised version created by a third party. Therefore, "0.8.1.a" does not indicate a version number of the application itself, as the application is currently incomplete and no versioning system has been implemented at this stage.

## Background of the Project
The "bitBuyer Project" was launched with the goal of enabling anyone to easily automate cryptocurrency trading. This initiative was based on three main factors observed as of October 2023: first, the absence of applications capable of automating cryptocurrency trading (at least none were found through the research conducted by Shohei KIMURA); second, the common practice of cryptocurrency exchanges providing various APIs (Application Programming Interfaces); and third, the advent of ChatGPT, which has made it possible for individuals to develop such applications rapidly and efficiently.

## The purpose of the project
The "bitBuyer Project" has adopted a policy of including an abundance of "beginner-friendly documentation" within its source code, as part of its mission to enable "anyone to easily automate cryptocurrency trading". This policy reflects consideration for the recent introduction of mandatory programming courses in Japan's educational system. The documentation is designed to ensure that "the source code itself functions as educational material". Python, a programming language known for its high-level abstraction and relatively easy comprehension by beginners, has been selected as the development language to support this educational purpose. Even though the use of Python may result in slight performance impacts on the application's automated trading algorithms, the project prioritizes the goal of "making it accessible to everyone".

## Platform Compatibility
"bitBuyer 0.8.1.a" is designed to operate on Shohei KIMURA's development environment, macOS. However, this does not exclude compatibility with other platforms such as Windows. As a fundamental development policy, the project minimizes the use of operating system-specific features wherever possible. In cases where dependencies on OS-specific functionality cannot be avoided, these dependencies are clearly separated. This approach allows third-party developers to optimize the application for other platforms with minimal effort, ensuring that extending or securing compatibility can be achieved relatively easily. The primary tasks required to extend or ensure compatibility are as follows:

* Modifications (or re-packaging) of libraries that depend on the ARM architecture of Apple Silicon.
* Adjustments to the AI processing components that utilize the Apple Neural Engine.

In particular, the latter requires more advanced knowledge and technical skills, and it is recommended that beginner programmers perform the tasks with the support of generative AI tools such as ChatGPT.

## Core Features
"bitBuyer 0.8.1.a" adopts AI technology for its automated trading algorithm. Primarily, it achieves automation by training AI models through online machine learning capabilities, deriving optimal trading decisions from the training data. The trained AI models are planned to be included in the GitHub repository, allowing users to start automated trading immediately by utilizing the downloaded models. As a result, the application will not feature the complex interfaces typical of traditional foreign exchange trading applications. Furthermore, users will not be required to configure settings involving specialized terminology before starting trading. Everything is pre-configured and pre-trained, enabling even those without prior experience in foreign exchange trading to begin using the application without stress. However, it is essential to note that risks inherent to cryptocurrency trading and potential tax obligations may arise. Users should ensure they are well-informed about these aspects before proceeding.

Another point to note is that the operational testing of "bitBuyer 0.8.1.a" is conducted exclusively on the cryptocurrency exchange "bitFlyer". Therefore, compatibility issues may arise when using the application with other exchanges or brokerages. To achieve a high level of generality in its design, "bitBuyer 0.8.1.a" also references the API documentation of exchanges such as "bitbank", "BitTrade", "Coincheck", and "GMO Coin" to ensure compatibility with their specifications. Additionally, in HTTP API requests, the request body supports not only the commonly used JSON format but also XML format and simple URL queries (the component responsible for executing HTTP API requests is currently under development). Authentication methods, including HMAC-SHA256, are supported as a standard, and compatibility with other authentication methods is under consideration. Furthermore, the application is designed to handle and normalize data from response payloads, ensuring compatibility with any response format returned by the exchanges. As a result of these measures, compatibility issues with exchanges have been minimized as much as possible. However, to perform automated trading on exchanges that were not referenced during the application's design phase, users will need to configure settings on the "Connection Settings" screen according to the specifications outlined in the API documentation of the respective exchange. If "bitBuyer 0.8.1.a" has a single drawback, it would be this configuration step.

## Additional Features
Given the nature of "bitBuyer 0.8.1.a", which performs automated cryptocurrency trading for assets like Bitcoin, the application is required to operate continuously, 24 hours a day, 365 days a year. To meet this requirement, it is essential to maximize the performance and memory efficiency of the AI processing components and other system components, minimizing resource usage on the user's environment as much as possible. As part of these considerations, a feature has been implemented to prevent system logs from accumulating beyond a certain limit. To provide an element of entertainment, "bitBuyer 0.8.1.a" includes a sidebar on the left side of the screen that displays system logs in Japanese, showing real-time details of ongoing processes. While this system log text can also serve debugging purposes, its primary goal is to enhance entertainment value. To improve memory efficiency, the system ensures that logs do not accumulate unnecessarily. That said, the AI processing component is responsible for the majority of resource usage, making performance optimization in this area the primary challenge at present.

* Profit Estimation Feature: as part of the application's entertainment value, a profit estimation feature is planned to be implemented. This feature will estimate future profits based on the current trading performance.
* CSV Export for Historical Data: typically, cryptocurrency exchanges provide functionality to generate reports summarizing trading performance. However, since "bitBuyer 0.8.1.a" will support simultaneous connections to multiple exchanges (up to five) and execute different trades concurrently, a feature is planned to consolidate trading performance from each exchange into a single CSV file for storage. That said, similar tasks can also be achieved using generative AI tools such as ChatGPT, making the implementation priority of this feature relatively low.

## Current Development Status
"bitBuyer 0.8.1.a" is currently under development for the component responsible for executing HTTP API requests. The features that have already been developed are summarized below.

Note: after a development hiatus from the end of June 2024 to the end of October 2024, the current focus is on enhancing the [official site](https://coin-clash-lab.com). Development will resume once this task is completed ([latest update](https://coin-clash-lab.com/2024/11/20/%E3%81%8A%E7%9F%A5%E3%82%89%E3%81%9B-%E3%83%97%E3%83%AD%E3%82%B8%E3%82%A7%E3%82%AF%E3%83%88%E5%8F%B2-%E6%9B%B4%E6%96%B0-%E4%BB%8A%E5%BE%8C-%E3%81%A4%E3%81%84%E3%81%A6)).

* Overall graphical user interface (GUI).
* System log display functionality.
* System log truncation functionality as needed.
* System log deletion functionality as needed.
* Data extraction and normalization functionality from response data (exceeding 1,400 lines).
* GUI for the "Connection Settings" screen corresponding to the above functionalities.
* AES encryption functionality for API keys and API secrets.

The following are the upcoming development plans.

1. Updates to the "Connection Settings" screen GUI corresponding to the execution of HTTP API requests.
1. A feature to periodically update encryption keys.
1. AI processing components (the detailed development flow will be discussed with ChatGPT in the future).
1. A GUI for monitoring the engine (automated trading algorithm) operational status.
1. A profit estimation feature.
1. A feature for exporting historical data to a CSV file.

Development plans will be added or modified as progress dictates.

## Preferences
Shohei KIMURA enjoys efficient coding practices that minimize redundant code while embracing the growth in the number of lines in a single main module. For this reason, he does not intend to split the main module into multiple modules (monolithic design). Consequently, the original version (0.8.1.a) will solely consist of the main module. Therefore, simply dividing the main module into multiple modules and redistributing it as a revised version is also permitted (modularization).

In Python, it is common practice to write function names in snake_case. However, Shohei KIMURA prefers not to follow this convention and instead uses UpperCamelCase for function names. Additionally, variable names are also written in UpperCamelCase. While this approach deviates from the educational value that this project aims to provide, Shohei KIMURA prioritizes his personal preference in this regard. Therefore, simply modifying this naming convention and redistributing the code as a revised version is also permitted.

## Would you consider making a donation?
This project is a fully open-source initiative and does not engage in any profit-oriented activities, including affiliate programs. For this reason, the developer, Shohei KIMURA, is working on this project purely as a social contribution effort. If you would like to make a donation, it would greatly contribute to his motivation.

Even a small gesture of support is greatly appreciated. Would you like to show your support for this project in your own way?<br>
[You can find the donation page here](https://www.paypal.com/ncp/payment/94AVNEYF53NCA).