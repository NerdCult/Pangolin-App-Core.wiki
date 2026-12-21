# Pangolin App Core Key Registry

Pangolin App Core uses a KeyRegistry class to provide keys. The built in PangolinKeyRegistry uses key_types string, env_var, and file. 
string: set getter_value to your key string
env_var: set getter_value to the name of your key's environment variable
file: set getter_value to the path of the file with your key

```python
class KeyRegistry(Protocol):
    ''' variation of the ComponentRegistry for api keys'''
    def register_key(self, name, key_type: str, getter_value: str):...
    ''' register an api key with a friendly name, a key_type that is used to control how to retrieve it, and a getter value that is used with the key_type to retrieve the key'''

    @property
    def available_keys(self) -> list[str]:...
    ''' list of the available keys by the friendly name used to register them'''

    def get_key(self, name: str) -> str:...
    ''' get the key for the specified friendly name '''
```