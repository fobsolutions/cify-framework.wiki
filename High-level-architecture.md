1. <a href="#core-components">Core components</a>
2. <a href="#open-methods">OpenApp and OpenBrowser methods</a>
3. <a href="#action-methods">Action methods</a>
2. <a href="#technology-stack">Technology stack</a>

<a name="core-components" ></a>
## Core components
![Framework core components](images/framework-core-components.png)

- **Configuration** - A set of framework configuration parameters

- **Device manager** - The main entry point of the framework. It handles all device sessions

- **Test device** - An abstract representations of targeted real devices and simulators/emulators. There are 3 supported test device categories:
    - Desktop - for desktop platforms (browsers only)
    - Android - for Android real devices and emulators (browsers and native apps) 
    - iOS - for iOS real devices and simulators (browsers and native apps)
    
- **Driver factory** - A component responsible for creating connections to real devices and emulators/simulators

- **Proxy** - A set of proxy classes framework uses to invoke methods based on test device category. This is where the "magic" happens

- **Actions and page objects** - Common and client specific implementations for WebDriver and WebElement methods

<a name="open-methods" ></a>
## OpenApp and OpenBrowser method implementation
![Framework open methods](images/framework-open-methods.png)

<a name="action-methods" ></a>
## Actions implementations
![Framework action methods](images/framework-action-methods.png)

<a name="technology-stack" ></a>
## Technology stack
- Groovy
- Selenium
- Appium