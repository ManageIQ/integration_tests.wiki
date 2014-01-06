`utils.conf`: YAML file loader
===

All YAML files stored in the `conf/` directory of the project are automatically parsed and loaded by the utils.conf module on request by the `utils.conf` module. The parsed files are exposed as importable attributes of the yaml file name in the module.

For example, consider the `conf/cfme_data.yaml` file:
```python
# Import utils.conf, use cfme_data with a fully qualified name
import utils.conf
provider = utils.conf.cfme_data['management_systems']['provider_name']
```

```python
# Access cfme_data as an attribute of conf
from utils import conf
provider = conf.cfme_data['management_systems']['provider_name']
```

```python
# Or just import cfme_data directly
from utils.conf import cfme_data
provider = .cfme_data['management_systems']['provider_name']
```

Local Configuration Overrides
===