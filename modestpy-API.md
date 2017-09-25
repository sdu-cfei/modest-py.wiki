# Introduction

Users are supposed to use only ``modestpy.Estimation`` class and its two methods ``estimate()`` and ``validate()``. The class wraps genetic algorithm (GA) and pattern search (PS) methods into a single combined estimation algorithm. All estimation settings are set during instantiation. Results of estimation and validation are saved in the working directory ``workdir`` (it must exist).

# Learn by examples

First define the following variables:

* ``workdir`` (_str_) - path to the working directory (it must exist)
* ``fmu_path`` (_str_) - path to the FMU compiled for your platform
* ``inp`` (_pandas.DataFrame_) - inputs, index given in seconds and named ``time``
* ``est`` (_dict(str : tuple(float, float, float))_) - dictionary mapping parameter names to tuples
  (initial guess, lower bound, upper bound)
* ``known`` (_dict(str : float)_) - dictionary mapping parameter names to known values
* ``ideal`` (_pandas.DataFrame_) - ideal solution (usually measurements), index given in seconds and named ``time``

Indexes of ``inp`` and ``ideal`` must be equal, i.e. ``inp.index == ideal.index`` must be ``True``.
Columns in ``inp`` and ``ideal`` must have the same names as model inputs and outputs, respectively. All model inputs must be present in ``inp``, but only chosen outputs may be included in ``ideal``. Data for each variable present in ``ideal`` are used to calculate the error function that is minimized by **modestpy**.

Now the parameters can be estimated using default settings:

```python
>>> session = Estimation(workdir, fmu_path, inp, known, est, ideal)
>>> estimates = session.estimate()  # Returns dict(str: float)
>>> err, res = session.validate()   # Returns tuple(float, pandas.DataFrame)
```

In addition to the returned ``estimates`` (names and values of estimated parameters), ``err`` (validation total root mean square error) and ``res`` (validation simulation result), extended results are saved in ``workdir``.

By default all data from ``inp`` and ``ideal`` are used in both estimation and validation. In other words, the simulation time taken into account is always from ``inp.index[0]`` to ``ideal.index[-1]``. To slice the data into separate learning and validation periods, additional arguments need to be defined:

* ``lp_n`` (_int_) - number of learning periods, randomly selected within ``lp_frame``
* ``lp_len`` (_float_) - length of single learning period
* ``lp_frame`` (_tuple(float, float)_) - beginning and end of learning time frame
* ``vp`` (_tuple(float, float)_) - validation period

To set the maximum number of GA and PS iterations and respective tolerances use the following arguments:

* ``ga_iter`` (_int_) - maximum number of genetic algorithm iterations (AKA generations)
* ``ps_iter`` (_int_) - maximum number of pattern search iterations
* ``ga_tol`` (_float_) - GA tolerance (accepted error)
* ``ps_tol`` (_float_) - PS tolerance (accepted error)

Often model parameters are used to define the initial condition in the model, in example initial temperature. The initial value has to be read from the measured data which is stored in ``ideal``. You can do this with the last optional argument:

* ``ic_param`` (_dict(str : str)_) - maps model parameters to column names in ``ideal``

Exemplary estimation using customized settings:

```python
>>> session = Estimation(workdir, fmu_path, inp, known, est, ideal,
                         lp_n=5, lp_len=25000, lp_frame=(0, 150000),
                         vp=(150000, 215940), ic_param={'Tstart': 'T'},
                         ga_iter=20, ps_iter=30, ga_tol=0.001, ps_tol=0.0001)

>>> estimates = session.estimate()
>>> err, res = session.validate()
```

If number of learning periods is more than 1, the estimated parameters can be calculated as average from all learning periods (default) or the best, i.e. with the lowest root mean square error. Use best estimates with caution as you can get an overfitted model. On the other hand, average parameters sometimes perform worse on unforseen data than best parameters. Average/best parameters can be specified explicitly and it advised to perform validation using both sets of parameters, e.g.:

```python
>>> estimates = session.estimate('avg')  # Default, can use also 'best' (non-default) instead of 'avg'
>>> err, res = session.validate('avg')   # Default
>>> err, res = session.validate('best')
```

All estimates are also saved in ``workdir`` so there is no need to call both ``estimate('avg')`` and ``estimate('best')``.

---
**NOTES**

* To switch off GA or PS, simply set the number of iterations to 0, e.g. 
  ``ga_iter=0`` or ``ps_iter=0``.

* Guess values of estimated parameters are taken into account only if GA is switched off, i.e. 
  ``ga_iter = 0``. Otherwise GA selects random initial guesses itself.

* ``inp`` and ``ideal`` DataFrames **must have** index named ``time``.
  This is to avoid a common user mistake of loading DataFrame from a csv
  and forgetting to set the right index. The index should be in seconds.

---

# Docstrings

## Instantiation

```python

def __init__(self, workdir, fmu_path, inp, known, est, ideal,
             lp_n=None, lp_len=None, lp_frame=None, vp=None,
             ic_param=None, ga_pop=None, ga_iter=None, ga_tol=None,
             ps_iter=None, ps_tol=None, opts=None, seed=None,
             ftype='RMSE', lhs=False):
        """
        Constructor.

        Index in DataFrames ``inp`` and ``ideal`` must be named 'time'
        and given in seconds. The index name assertion check is
        implemented to avoid situations in which a user reads DataFrame
        from a csv and forgets to use ``DataFrame.set_index(column_name)``
        (it happens quite often...).

        Guess value of estimated parameters is taken into account only
        if GA is switched of, i.e. ``ga_iter = 0``. Otherwise, GA
        selects random guesses itself.

        The parameter ``seed`` can be used to control the randomness
        of the GA, e.g. to make the result repetitive.Check ``random.seed()``
        from the ``random`` package if you don't know how random seeds work.

        Parameters:
        -----------
        workdir: str
            Output directory, must exist
        fmu_path: str
            Absolute path to the FMU
        inp: pandas.DataFrame
            Input data, index given in seconds and named ``time``
        known: dict(str: float)
            Dictionary with known parameters (``parameter_name: value``)
        est: dict(str: tuple(float, float, float))
            Dictionary defining estimated parameters,
            (``par_name: (guess value, lo limit, hi limit)``)
        ideal: pandas.DataFrame
            Ideal solution (usually measurements), 
            index in seconds and named ``time``
        lp_n: int or None
            Number of learning periods, one if ``None``
        lp_len: float or None
            Length of a single learning period, entire ``lp_frame`` if ``None``
        lp_frame: tupe of floats or None
            Learning period time frame, entire data set if ``None``
        vp: tuple(float, float) or None
            Validation period, entire data set if ``None``
        ic_param: dict(str, str) or None
            Mapping between model parameters used for IC and variables from ``ideal``
        ga_pop: int or None
            GA population size, if None ``ga_pop`` is chosen automatically based on the number of parameters
        ga_iter: int or None
            Maximum number of GA iterations (generations). If 0, GA is switched off. Default: 50.
        ga_tol: float or None
            GA tolerance (accepted error)
        ps_iter: int or None
            Maximum number of PS iterations. If 0, PS is switched off. Default: 50.
        ps_tol: float or None
            PS tolerance (accepted error)
        opts: dict or None
            Additional options to be passed to the FMI model (e.g. solver tolerance)
        seed: None or int
            Random number seed. If None, current time or OS specific randomness is used.
        ftype: string
            Cost function type. Currently 'NRMSE' (advised for multi-objective estimation) or 'RMSE'.
        lhs: bool
            If True, initial guess is chosen using Lating Hypercube Sampling
        """
```

## Estimation

```python
    def estimate(self, get_type='best'):
        """
        Estimates parameters using the previously defined settings.

        Returns average or best estimates depending on ``get_type``.
        Average parameters are calculated as arithmetic average
        from all learning periods. Best parameters are those which
        resulted in the lowest error during respective learning period.
        Estimates obtained with 'avg' may be suboptimal, but there is
        higher chance to avoid overfitting. Estimates obtained with 'best'
        sometimes perform better (especially when the error function is 
        convex), and sometimes can be overfitted.

        The chosen type of estimates ('avg' or 'best') is saved
        in a csv file ``final_estimates.csv`` in the working directory.
        In addition estimates and errors from all learning periods 
        are saved in ``all_estimates.csv``.

        Parameters
        ----------
        get_type: str, default 'best'
            Type of returned estimates: 'avg' or 'best'

        Returns
        -------
        dict(str: float)
        """
```

## Validation

```python
    def validate(self, use_type='best'):
        """
        Performs a simulation with estimated parameters (average or best) 
        for the previously selected validation period.

        Parameters
        ----------
        use_type: string, default 'avg'
            Type of estimates to use ('avg' or 'best')

        Returns
        -------
        dict
            Validation error, keys: 'tot', '<var1>', '<var2>', ...
        pandas.DataFrame
            Simulation result
        """
```

