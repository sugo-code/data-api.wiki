# Data API
Welcome to the data-api wiki!


## Description
This is an API for notifies managers when a parameter’s threshold is reached.

> ### Requirements


## Installation and Usage
The application is a microservice of [Sugo-code](https://github.com/sugo-code), it requires the installation of the other microservices for correct operation

> ### Installation
1. First of all download the app from git

2. Install the dependencies
```
npm install
```

3. Create the .env configuration file
> > ### Environment variables
 **PORT**            : app port                   (eg. `3000`)

 **POSTGRESQL_URL**  : postgres connection string (eg. `postgres://user:pass@localhost:5432/db`)

 **INFLUXDB_URL**    : influxdb url               (eg. `http://localhost:8086`)\
 **INFLUXDB_TOKEN**  : influxdb api token         (eg. `234567890309876542q`)\
 **INFLUXDB_BUCKET** : influxdb bucket            (eg. `default`)\
 **INFLUXDB_ORG**    : influxdb organization      (eg. `org-1`)
 
 **RABBITMQ_URL**    : rabbitmq connection string (eg. `amqp://localhost`)


> ### Usage
```
npm start
```


## Contributing
This project does not require contributions


## Credits
* Nicola Bovolato / [Nicola Bovolato](https://github.com/nicola-bovolato)
* Donadel Riccardo / [DemonDonny3](https://github.com/DemonDonny3)
* Zanetti Andrea / [andreazanetti92](https://github.com/andreazanetti92)


## License
MIT License

Copyright (c) [year] [fullname]

Permission is hereby granted, free of charge, to any person obtaining a copy
of this software and associated documentation files (the "Software"), to deal
in the Software without restriction, including without limitation the rights
to use, copy, modify, merge, publish, distribute, sublicense, and/or sell
copies of the Software, and to permit persons to whom the Software is
furnished to do so, subject to the following conditions:

The above copyright notice and this permission notice shall be included in all
copies or substantial portions of the Software.

THE SOFTWARE IS PROVIDED "AS IS", WITHOUT WARRANTY OF ANY KIND, EXPRESS OR
IMPLIED, INCLUDING BUT NOT LIMITED TO THE WARRANTIES OF MERCHANTABILITY,
FITNESS FOR A PARTICULAR PURPOSE AND NONINFRINGEMENT. IN NO EVENT SHALL THE
AUTHORS OR COPYRIGHT HOLDERS BE LIABLE FOR ANY CLAIM, DAMAGES OR OTHER
LIABILITY, WHETHER IN AN ACTION OF CONTRACT, TORT OR OTHERWISE, ARISING FROM,
OUT OF OR IN CONNECTION WITH THE SOFTWARE OR THE USE OR OTHER DEALINGS IN THE
SOFTWARE.
