<!--
Copyright (c) 2025 Mark Mizzi

This file is part of SimCommSys.

SimCommSys is free software: you can redistribute it and/or modify
it under the terms of the GNU General Public License as published by
the Free Software Foundation, either version 3 of the License, or
(at your option) any later version.

SimCommSys is distributed in the hope that it will be useful,
but WITHOUT ANY WARRANTY; without even the implied warranty of
MERCHANTABILITY or FITNESS FOR A PARTICULAR PURPOSE.  See the
GNU General Public License for more details.

You should have received a copy of the GNU General Public License
along with SimCommSys.  If not, see <http://www.gnu.org/licenses/>.
-->

**Author:** Mark Mizzi

# Adding new executors

The main reason for extending `simcommsys-utils` is to add support for new execution contexts. This section provides a guide on how to do this.

Execution contexts are represented in the tool by a subclass of the abstract base class `SimcommsysExecutor`, which can be found under `executors.py`.

In order to implement a new executor, subclass this class:

``` py
class MySimcommsysExecutor(SimcommsysExecutor):
    ...
```

## Implementing the `run()` method

`SimcommsysExecutor` contains just one method which needs to be implemented by the subclass:

``` py
class SimcommsysExecutor(abc.ABC):
    # ...

    @abc.abstractmethod
    def run(
        self,
        build_version: str,
        build_variant: str,
        build_config: SimcommsysBuildConfig,
        jobs: list[SimcommsysJob],
        dry_run: bool = False,
        **jobparams,
    ):
        """
        Runs several simcommsys simulations on a remote.
        """
        raise NotImplementedError
```

This method is responsible for running an individual job group specified in a YAML job file (see [Usage instructions](/usage)). A specification of each job in the group is passed via the `jobs` argument. `build_version`, `build_variant`, and `build_config` indicate the Simcommsys binary to be used.

In the subclass implementation of `run()`, `**jobparams` should be replaced with any keyword arguments that your executor should support for job groups.

For example, the `SlurmSimcommsysExecutor` has the following signature for `run()`:

``` py
class SlurmSimcommsysExecutor(SimcommsysExecutor):
    # ...

    def run(  # type:ignore
        self,
        build_version: str,
        build_variant: str,
        build_config: SimcommsysBuildConfig,
        jobs: list[SimcommsysJob],
        dry_run: bool = False,
        *,
        partition: str,
        gres: list[str] | None = None,
        memlimit_gb: int,
        timeout_mins: int,
        nodelist: list[str] | str | None = None,
    ):
```

meaning that each job group in a valid YAML job file can/must end with the following options:
``` yaml
jobs:
    mygroup:
        # ...
        partition: "mypartition"
        gres:
            - "gpu:ampere:1"
        memlimit_gb: 100
        # ...
```

Keyword arguments which are given a default value are optional in the YAML job file, whereas others are mandatory. For example in the above example, `gres` can be excluded from the job file, while `memlimit_gb` cannot.

Note also that if you are using a type checker, you must add a `# type:ignore` comment around the signature of your `run()` implementation, as type checkers do not like us changing the signature of `run()` from the generic kwargs specifier `**jobparams` in the superclass to a set of specific keyword arguments in the subclass (works fine with Python itself though).

When implementing the `run()` method, you do not need to construct Simcommsys commands yourself. Instead you can use the protected method `SimcommsysExecutor._get_simcommsys_cmd()` which returns a string containing the Simcommsys invocation (except for the `-e` parameter, which usually depends on the executor being used).

## Constructor for the custom executor

Another place where you can customize your executor is by implementing the `__init__` method. Here you can specify any keyword arguments which can/must be included under the `executor:` section of a YAML job file.

Taking `SlurmSimcommsysExecutor` as an example, once again, we have:

``` py
class SlurmSimcommsysExecutor(SimcommsysExecutor):
    def __init__(
        self,
        *,
        email: str,
        account: str,
        cancel_on_failure: bool = True
    ):
        self.email = email
        self.account = account
        self.cancel_on_failure = cancel_on_failure
```

This means that when specifying this executor in the YAML job file (see [Usage instructions](/usage)), we can include extra parameters like:

``` yaml
executor:
    type: slurm
    email: "john.smith@gmail.com"
    account: "myslurmaccount"
    # ...
```

Once again, arguments which do not have a default are mandatory (must appear in the YAML job file).

When implementing an executor, you must choose which parameters you place in the `__init__` method, and which ones you place in the `run()` method. The choice is not always obvious, but keep in mind that parameters in the `run()` method can (and must) be customized per job group, whereas ones in the `__init__` method are "global", i.e. they apply to every run performed by the executor.

## Registering your executor

In a YAML job file, the executor class is indicated by the `executor.type` option (see [Usage instructions](/usage)). The `SimcommsysExecutorType` enum in `executors.py` acts as a translator between the string value given in `executor.type` and the actual `SimcommsysExecutor` subclass.

In order to register your new executor as a valid option for use in YAML job files, you must therefore add to this enum. Firstly, add a value at the end of the list of enums:

``` py
class SimcommsysExecutorType(str, Enum):
    # ...
    SLURM = "slurm"
    # ...
    MYEXECUTOR = "myexecutor"
```

Next, implement the mapping between the string value you added in the last step, and your executor type by adding a case statement at the end of the `executor_type` method:

``` py
class SimcommsysExecutorType(str, Enum):
    # ...
    @property
    def executor_type(self) -> type[SimcommsysExecutor]:
        match self:
            # ...
            case self.MYEXECUTOR:
                return MySimcommsysExecutor
```

You can now use your executor class in a YAML job file by specifying:

``` yaml
executor:
    type: myexecutor
```
