## Introduction

The following Git repo is a technical test in order to apply as data Core developer to QRT compangy.

It's simulate a little spaceship which need too select a fare in a list of contracts in order to maximize it's income.

For example, you got the following list of contracts:

```{python}
[
{"name": "Contract1", "start": 0, "duration": 5, "price": 10},
{"name": "Contract2", "start": 3, "duration": 7, "price": 14},
{"name": "Contract3", "start": 5, "duration": 9, "price": 8},
{"name": "Contract4", "start": 5, "duration": 9, "price": 7}
]
```

If you select the first contract, you only could select contracts 3 and 4 at the end of contract 1.
Then, your fare path an total income was:

```{python}
{
"income": 18,
"path": ["Contract1", "Contract3"]
}
```


## Using

### Web server

First, you need to launch the web server in order to open the endpoint '/spaceship/optimize'.
Before, please fill correctly the following configuration file

```{python}
{
    "verbose": false,
    "debug": false,
    "formated": false,
    "target_script": "/my_path/../QRT/main_rental.py",
    "target_script_config": "/my_path/../QRT/config/main_config.json",
    "route": "/spaceship/optimize",
    "host": "127.0.0.1",
    "port": "8080"
}
```
| Key                  | Description                                         |
|----------------------|-----------------------------------------------------|
| verbose              | True/False, if you want to display details          |
| debug                | True/False, if you want to display more details     |
| formated             | True/False, in order to have a strict displaying    |
| target_script        | script should be launch to solve the rental problem |
| target_script_config | require configuration for previous script           |
| route                | endpoint of the api                                 |
| host                 | host to launch the api                              |
| port                 | port to launch the api                              |

#### Main.py script configuration

You also need to fill the a configuration the main python script as below example:
```{python}
{
    "datetime_format": "%d/%m/%y %H:%M:%S",
    "encoding_format": "utf8",
    "verbose": false,
    "debug": false,
    "formated": true,
    "path_log_folder" : "/my_path/../QRT/logs",
    "windows": 1000
}
```

| Key             | Description                                      |
|-----------------|--------------------------------------------------|
| verbose         | True/False, if you want to display details       |
| debug           | True/False, if you want to display more details  |
| formated        | True/False, in order to have a strict displaying |
| datetime_format | display system time format                       |
| path_log_folder | folder where save logs                           |
| windows         | contracts windows selection                      |

### Launch the web server

And launch the following command on your shell.

Remark: both of previous configurations should be on /config folder.

```{text}
python server.py --config "/my_path/../QRT/config/server_config.json" --verbose --debug --formated
```

This command will launch the API. You can now, 

### POST request

Two possibilites are allow:
- for light payloads: directly copy/paste the bellow url directly on a browser.
- for heavy payloads (more than 10k contracts).

But, in all cases, you must use the bellow url:

```{text}
http://127.0.0.1:8080/spaceship/optimize?contracts=[....YOUR LIST OF CONTRACTS HERE...]
```
By example:

```{text}
http://127.0.0.1:8080/spaceship/optimize?contracts=[{name:Contract1,start:0,duration:5,price:10},{name:Contract2,start:3,duration:7,price:14},{name:Contract3,start:5,duration:9,price:8},{name:Contract4,start:5,duration:9,price:7}]
```

And, the web server should be return this:

![Basic result](https://github.com/armandLeonardi/QRT/blob/main/img/qrt_result.png)

#### Heavy payloads

Web browser are not design to work with to much long url. Nevertheless, you can request QRT endpoint by using "request' python module directly on a script:

```{python}
import json
import datetime
import requests

# load your payload as list of dictionaries
contracts = json.load(open(r"my_path/../my_heavy_payload.json", 'r', encoding='utf8'))

# execute your POST request
start = datetime.datetime.now()
response = requests.post(f"http://127.0.0.1:8080/spaceship/optimize?contracts={contracts}", timeout=300)
end = datetime.datetime.now()
print(end - start)  # display time elapse
print(response.json())  # display the result (same as return on you browser)
```

You should get the result on you python shell

## Details

But, whats really happend under the hood ?

The main problem, particulary for heavy payloads, is to optimize the income against a computing time.
For light payload, we can selected the first contract (min start date) and when it finish, select the closet with the highest income and again.

But, for large payloads, the computing was too long. Then you can drive the computing time with a 'selection windows'.
In other way the algorithm no just focus on 2 or 3 closest contracts but on 10, 50 or whatever next future fares.
It select the more profitable one by computing the profitable ratio:

$$R = max\\{\frac{price_i}{duraction_i} \\}_{t, t^{'}}$$

Sometime, more than one contract could have the higher ratio, then algorithm select the nearest.

And, when the next contract was selected, all past contracts or contract with a start date smallest than current date as removed from principal table. Then, the selection time continuously reduce as the spaceship work.

What are the consequence of a selection windows ?

Of course a long selection windows reduce the global income but also reduce the computing time. We choose to select the more profitable contract on a short sub list of contract even if an sub-path as localy more profitable.

![](https://github.com/armandLeonardi/QRT/blob/main/img/qrt_schema.png)

As show previous schema, we accept the first path P1 was less profitable than the second path P+1+P2+P3 in order to gain computing time.

## Discussion and future propositions

Of course previous algorithm isn't the most graceful but we can easily work on computing time with only one parameter: the windows width.
Othewise We can imagine a variable windows width in order to sometime choose the closet contract, if no one of contracts on the sub list really standout from the others.

### Multithreading

An other solution, only technical, could be too parallelized computing with multithreading.
The idea was to cut the main list of contract and compute the most optimized sub path and concatenate results.

![](https://github.com/armandLeonardi/QRT/blob/main/img/qrt_schema2.png)

### Heuristic approach

The most efficient algorithm for this type of problem was the heuristic approach. In other word, we propose an individual look of paths as binary vector.

- Firstly we generate a population of $N$ vectors with binaries values. 1 mean : contract was honored, 0 contract was reject.
- We compute a score for each of them wit the folling equation (this an simple example):

 $$S_k = \sum_{i=1}^{N} \frac{price_i}{duraction_i} $$

k-th individual
- Only select the 20% with the highest score
- Generate children from this sub selected list of individuals with two operations:
    - randomly choose two individuals (the parents) and cross sub parts of them in order to 'create' a child composed in part by each parents.
    - randomly update a contract (1 became 0 and 0 became 1)
- repeat previous actions until the score continue to increase.

This is just a draft of heuristic approach, of course we can take in account many other constraint.
For more precision you can check this link: [Genetic Algorithm](https://en.wikipedia.org/wiki/Genetic_algorithm)


