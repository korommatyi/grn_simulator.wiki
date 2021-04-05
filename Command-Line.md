# Parameters
The program expects or accepts the following parameters:
* -r <REACTIONS_FILE>: This is the provide path to the 'reactions file'. This 'reactions file' contains information on reactions in the system. Used as input to the program.
* -i <INI_STATE_FILE>: This is the provide path to the 'initial state file'. This 'initial state file' contains information on the initial state of the system. Used as input to the program.
* -o <RESULTS_FILE>: This is the path to the results file. The simulation results are stored here
* -s <SEED>: This is the seed for the pseudo-random number generator used for simulation runs. Use it for completely repeatable results. This parameter is optional.

# File format

## Reactions file
The reactions file is a yaml file with the following content:
```
reactions:
  - reaction_parameter: 0.2
    inputs:
      - name: H2
        quantity: 2
      - name: O2
        quantity: 1
    outputs:
      - name: H2O
        quantity: 2
```

## Initial state file
This is a text file that contains one line per molecule; each line is formatted in the following way:
```
name: quantity
```

Here "name" is the name of the molecule, and "quantity" is the initial quantity of this molecule.

## Results file
The results file is created in CSV format, with each row containing the following information:
* time stamp
* quantity of each molecule in the system; the ordering of molecules is the same as in the initial state file
