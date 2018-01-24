# Table of contents
- [[Logger|XBotLogger#logger]]
    - [[Severity levels|XBotLogger#severity-levels]]
    - [[Message types|XBotLogger#message-types]]
    - [[Quick start|XBotLogger#quick-start]]
- [[MatLogger|XBotLogger#matlogger]]
    - [[Quick start|XBotLogger#quick-start-1]]


## Logger 

The header file `XBotInterface/Logger.hpp` contains a simple and lightweight **console logging** utility, providing differently-colored messages depending on semantics (info, warnings, errors or success messages), and also severity levels. Even though more complete logging libraries exist, to the best of the author's knowledge, none of these can be used inside a **real-time** thread.

### Severity levels

A useful feature of a logging library is the ability to specify the severity of each messages. For example, some message should be only displayed when debugging code, while other (like error messages) should be displayed also in production code. The *Logger* library defines five severity levels:
- **debug**, which is meant for messages that you never want to show, except when debugging a specific section of code
- **low**, for messages that you do not want to show in a non-verbose mode
- **medium**, for messages that may interest the user, also in non-verbose mode
- **high**, for messages that the user will absolutely want to see
- **fatal**, for when a fatal error happens in the system

### Message types

The *Logger* defines four types of messages, each of which is displayed with a different color and a different header
- **info**, displayed in white with a bold [info] header. By default, information messages have **low** severity.
- **warning**, displayed in yellow with a bold [warning] header. By default, warnings have **medium** severity.
- **error**, displayed in red with a bold [error] header. By default, error messages have **high** severity.
- **success**, displayed in green with a bold [success] header. By default, success messages have **low** severity.

### Quick start
The simple program below shows the basic usage of the package. Notice how the library supports both a **printf-like API** and an **ostream-based API**.
```c++
#include <XBotInterface/Logger.hpp>
#include <Eigen/Dense>

using XBot::Logger;

int main(int argc, char ** argv)
{
    /* The default severity level is LOW, set it to HIGH */
    Logger::SetVerbosityLevel(Logger::Severity::HIGH);

    /* In verbose mode prints all messages with severity >= LOW */
    if(argc > 1 && std::string(argv[1]) == "--verbose")
    {
        Logger::SetVerbosityLevel(Logger::Severity::LOW); 
    }

    Logger::info("Starting main with %d args... \n", argc);  // low severity info message

    Logger::info(Logger::Severity::HIGH, "Important information, PI = %f! \n", 3.14);  // high severity info message

    Logger::warning() << "Besides the prinf-like API, also methods returning ostream& are available" << Logger::endl(); // medium severity warning

    Eigen::MatrixXd matrix;
    matrix.setRandom(3,6);

    Logger::success(Logger::Severity::HIGH) << "This way, you can print, for instance, a matrix... \n" << matrix << Logger::endl(); // medium severity warning


}
```

`user@pc-name:$ ./logger_example`     
![logger example](https://preview.ibb.co/efC9Eb/Screenshot_from_2017_12_09_22_11_16.png)      
`user@pc-name:$ ./logger_example --verbose`      
![verbose logger](https://preview.ibb.co/ezV1Sw/Screenshot_from_2017_12_09_22_15_15.png)


## MatLogger 
[TBD]
### Quick start
In this simple code, the *MatLogger* library is used to:
1) log a stream of data in the following forms: `std::vector<double>`, `Eigen::VectorXd`, `Eigen::MatrixXd`, `double`
2) log a single, big matrix

The code will generate a `.mat` files inside the `/tmp` folder
```c++
#include <XBotLogger/Logger.hpp>
#include <unistd.h>

int main(int argc, char **argv){

    using XBot::MatLogger;
    
    /* Create matlogger */
    auto logger = MatLogger::getLogger("/tmp/example_log");
    
    /* Log some useless data streams */
    std::vector<double> std_values;
    Eigen::VectorXd eigen_values;
    Eigen::MatrixXd eigen_values_matrix;
    double scalar_value;
    
    for(int i = 0; i < 100; i++)
    {
        std_values.assign(10, std::sin(2*M_PI*i/20));
        eigen_values.setRandom(15);
        eigen_values_matrix.setRandom(4,4);
        scalar_value = std::sin(2*M_PI*i/20);
        
        logger->add("std_values", std_values);
        logger->add("eigen_values", eigen_values);
        logger->add("eigen_values_matrix", eigen_values_matrix);
        logger->add("scalar_value", scalar_value);
    }
    
    /* Save one giant matrix */
    eigen_values_matrix.setRandom(30, 70);
    logger->log("giant_matrix", eigen_values_matrix);
    
    /* Save to disk */
    logger->flush();

}
```

## Utils 
[TBD]