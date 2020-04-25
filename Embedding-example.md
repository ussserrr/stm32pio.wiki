```python
>>> # Import the core library containing the main class - Stm32pio - representing the single project
>>> import stm32pio.lib
>>> 
>>> # Instantiate the project. We can pass parameters at the creation stage ...
>>> project = stm32pio.lib.Stm32pio('./stm32pio-test-project',
...                                 parameters={ 'project': { 'board': 'nucleo_f429zi' } })
>>> # ... or later when there will be a need to do so
>>> project.config.set('project', 'board', 'nucleo_f031k6')
>>> 
>>> # Now we can apply any actions by invoking the methods and properties
>>> project.save_config()  # this will save the configuration file stm32pio.ini to the project folder
0
>>> 
>>> # The state can be tracked at any point
>>> print(project.state)  # or ...
[*]  .ioc file is present
[*]  stm32pio initialized
[ ]  CubeMX code generated
[ ]  PlatformIO project initialized
[ ]  PlatformIO project patched
[ ]  PlatformIO project built
>>> print(project.state[stm32pio.lib.ProjectStage.INITIALIZED] == True)  # or ...
True
>>> print(project.state.current_stage)
stm32pio initialized
>>> 
>>> # If we do not setup logging in our code the inner logging.Logger instance is not allowed
>>> # to propagate its messages though
>>> project.generate_code()  # we do not see any output here
0
>>> 
>>> # But we can help it by configuring some logging schema
>>> import logging
>>> logger = logging.getLogger(stm32pio.lib.__name__)  # you can provide the logger to the instance by yourself on the
>>>                                                    # initialization stage to avoid necessarily specifying such a prefix
>>> logger.setLevel(logging.INFO)  # use logging.DEBUG for the verbose output
>>> handler = logging.StreamHandler()  # default STDERR stream
>>> handler.setFormatter(logging.Formatter('%(levelname)s %(message)s'))
>>> logger.addHandler(handler)
>>> 
>>> # Let's try again
>>> project.pio_init()  # now there should be handful logging records!
INFO starting PlatformIO project initialization...
INFO successful PlatformIO project initialization
0
>>> 
>>> 
>>> # But we can help it by configuring some logging schema
>>> # Finally, you can use the high-level API - same as in the CLI version of the application - to perform complete tasks
>>> project.clean()  # clean up the previous results first
>>> import stm32pio.app
>>> return_code = stm32pio.app.main(sys_argv=['new', '-d', './stm32pio-test-project', '-b', 'nucleo_f031k6'])
INFO     starting to generate a code from the CubeMX .ioc file...
INFO     successful code generation
INFO     starting PlatformIO project initialization...
INFO     successful PlatformIO project initialization
INFO     project has been patched
>>> print(return_code)
0
```

The full snippet:
```python
# Import the core library containing the main class - Stm32pio - representing the single project
import stm32pio.lib

# Instantiate the project. We can pass parameters at the creation stage ...
project = stm32pio.lib.Stm32pio('./stm32pio-test-project',
                                parameters={ 'project': { 'board': 'nucleo_f429zi' } })
# ... or later when there will be a need to do so
project.config.set('project', 'board', 'nucleo_f031k6')

# Now we can apply any actions by invoking the methods and properties
project.save_config()  # this will save the configuration file stm32pio.ini to the project folder

# The state can be tracked at any point
print(project.state)  # or ...
print(project.state[stm32pio.lib.ProjectStage.INITIALIZED] == True)  # or ...
print(project.state.current_stage)

# If we do not setup logging in our code the inner logging.Logger instance is not allowed
# to propagate its messages though
project.generate_code()  # we do not see any output here

# But we can help it by configuring some logging schema
import logging
logger = logging.getLogger(stm32pio.lib.__name__)  # you can provide the logger to the instance by yourself on the
                                                   # initialization stage to avoid necessarily specifying such a prefix
logger.setLevel(logging.INFO)  # use logging.DEBUG for the verbose output
handler = logging.StreamHandler()  # default STDERR stream
handler.setFormatter(logging.Formatter('%(levelname)s %(message)s'))
logger.addHandler(handler)

# Let's try again
project.pio_init()  # now there should be handful logging records!


# Finally, you can use the high-level API - same as in the CLI version of the application - to perform complete tasks
project.clean()  # clean up the previous results first
import stm32pio.app
return_code = stm32pio.app.main(sys_argv=['new', '-d', './stm32pio-test-project', '-b', 'nucleo_f031k6'])
print(return_code)
```