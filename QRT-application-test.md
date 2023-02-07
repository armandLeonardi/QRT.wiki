## Introduction

The Git repo is a technical test in order to apply as data Core developer to QRT compangy.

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

```{python}

```

## Details

## Future propositions

### Multithreading

### Heuristic approach