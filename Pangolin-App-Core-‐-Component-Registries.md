# Pangolin App Core Component Registries

All component registries (memory, skills, tools, guardrails) use the same interface. The AppManager holds these and uses them to provide available options, init params, and doc strings. 

```python

class ComponentRegistry(Protocol):
    ''' base protocol for registering and providing components '''
    def register_manager(self, name, manager: Any):...

    @property
    def available_managers(self) -> list[str]:...
    ''' provide the list of the managers available '''

    def get_manager_constructor_params(self, name: str) -> list:...
    ''' provide the args for the specified managers constructor '''

    def get_manager(self, name: str, *args) -> Any:...
    ''' call the specified manager constructor with the provided args'''

    def get_manager_constructor_doc_str(self, name: str) -> str:...
    ''' if the __init__ method has a doc string this returns it'''

```