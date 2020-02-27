## How to create a plugin for THETHE (obsoleted, pending update)

Plugins affect one or more resources. It may have a frontend counterpart written as a Vue (javascript) component. Plugins must registers itself to describe what they do, etc.

When the plugin is launched it may be queued in a Celery queue for background processing (or not, depending in the kind of tasks, actions, etc.)

A plugin does have the following structure:

### Python plugin

```python
# Put your Python standard libraries below this comment
import traceback

# Put your external dependencies here


# [OPTIONAL] - Does your plugin need API-Keys?
from tasks.api_keys import KeyRing

API_KEY = KeyRing().get("YOUR_PLUGIN_NAME")


# [DONOTDELETE] - Internal usage dependencies
from server.entities.resource import Resources, ResourceType
from server.plugins.plugin_base import finishing_task
from tasks.tasks import celery_app


"""
    RESOURCE_TARGET

    What kind of resource can this plugin handle on?

    Choices are:

        Resource.Type.DOMAIN
        Resource.Type.HASH
        Resource.Type.IPv4
        Resource.Type.URL
        Resource.Type.USERNAME

"""

# Example:
RESOURCE_TARGET = [ResourceType.DOMAIN, ResourceType.EMAIL]


"""

    PLUGIN_NAME

        A name for your plugin. Do not use spaces or non-alphanumerics symbols.

    PLUGIN_DESCRIPTION

        One line description of your plugin main functionality. Be brief.

"""

# Example:
PLUGIN_NAME = "plugin_name"
PLUGIN_DESCRIPTION = "Lists all the people working in a company with their name and email address found on the web"


"""

    PLUGIN_IS_ACTIVE = True

        True means the plugin works by "calling" directly to the target resource.

    PLUGIN_AUTOSTART = False

        If True, the plugin will be automatically run when a new resource is added.

    PLUGIN_DISABLE = False

        If True, the plugin neither will be loaded nor will be shown in thethe. Use for development.
    
    PLUGIN_API_KEY = True

        If True, there is a api key in database, false is there is not api key.

"""

PLUGIN_IS_ACTIVE = False
PLUGIN_AUTOSTART = False
PLUGIN_DISABLE = False
PLUGIN_API_KEY = True


"""

    YOUR CONSTANTS

        Put here your CONSTS. Stuff like:

            API_ENDPOINT = "https://api.endpoint.com/v2/"

        etc.

"""

API_ENDPOINT = "https://api.endpoint.com/v2/"


"""
    Main class. A container for metadata and main action.

    In a 99% percent of cases you would not touch this.

"""


class Plugin:
    name = PLUGIN_NAME
    description = PLUGIN_DESCRIPTION
    is_active = PLUGIN_IS_ACTIVE
    autostart = PLUGIN_AUTOSTART

    def __init__(self, resource, project_id):
        self.project_id = project_id
        self.resource = resource

    def do(self):
        resource_type = self.resource.get_type()

        try:
            to_task = {
                "target": self.resource.get_data()["canonical_name"],
                "resource_id": self.resource.get_id_as_string(),
                "project_id": self.project_id,
                "resource_type": resource_type.value,
                "plugin_name": Plugin.name,
            }
            main.delay(**to_task)

        except Exception as e:
            tb1 = traceback.TracebackException.from_exception(e)
            print("".join(tb1.format()))


"""
    Main function.

        This is the function where all magic have to happen.

        If your plugin works in a different way for each resource type it
        handle do it like the snippet below.


"""


@celery_app.task
def main(plugin_name, project_id, resource_id, resource_type, target):
    try:
        query_result = None

        resource_type = ResourceType(resource_type)
        if resource_type == ResourceType.DOMAIN:
            query_result = auxiliary_function_1(target)
        elif resource_type == ResourceType.EMAIL:
            query_result = auxiliary_function_2(target)
        else:
            print(f"[{PLUGIN_NAME}]: Resource type does not found")

        finishing_task(
            plugin_name, project_id, resource_id, resource_type, query_result
        )

    except Exception as e:
        tb1 = traceback.TracebackException.from_exception(e)
        print("".join(tb1.format()))


"""
    Auxiliary functions.

        If you need (and you will) more functions feel free to put it below.
        Do not forget to NOT decorate them like main with @celery_app.task

"""


def auxiliary_function_1(target):
    # requests.get(API_ENDPOINT) ...
    pass


def auxiliary_function_2(target):
    # requests.get(API_ENDPOINT) ...
    pass
```

### Vue component

---

Finally, the frontend **MIGHT** know hot to represent the results as a view. As the system is designed to support dynamic load of plugins all the Vue components are loaded under demand via the **DynamicComponent** component.

Plugins must have an entry into the **frontend/src/components/templates/\<plugin name\>/index.vue**

Here you must deal with the plugins results presentation. As an example (taken from GeoIP plugin):

```javascript
<template>
  <v-layout row pt-2 wrap class="subheading">
    <v-flex lg5>
      <v-flex>
        <v-card>
          <v-card-title primary-title>
            <span class="subheading">Geolocalization</span>
          </v-card-title>
          <v-divider></v-divider>
          <v-card-text>
            <v-layout row>
              <v-flex lg-6 class="text-xs-left">
                <v-layout column>
                  <v-flex>
                    <v-label>Continent:</v-label>
                  </v-flex>
                  <v-flex>
                    <v-label>Country:</v-label>
                  </v-flex>
                  <v-flex>
                    <v-label>Region:</v-label>
                  </v-flex>
                  <v-flex>
                    <v-label>City:</v-label>
                  </v-flex>
                  <v-flex>
                    <v-label>Zip:</v-label>
                  </v-flex>
                  <v-flex>
                    <v-label>Latitude:</v-label>
                  </v-flex>
                  <v-flex>
                    <v-label>Longitude:</v-label>
                  </v-flex>
                  <v-flex v-if="resource.country_code">
                    <v-label>Flag:</v-label>
                  </v-flex>
                </v-layout>
              </v-flex>
              <v-flex lg-6 class="text-xs-right">
                <v-layout column>
                  <v-flex>{{ resource.continent_name }}</v-flex>
                  <v-flex>{{ resource.country_name }}</v-flex>
                  <v-flex>{{ resource.region_name }}</v-flex>
                  <v-flex>{{ resource.city }}</v-flex>
                  <v-flex>{{ resource.zip }}</v-flex>
                  <v-flex>{{ resource.latitude }}</v-flex>
                  <v-flex>{{ resource.longitude }}</v-flex>
                  <v-flex v-if="resource.country_code">
                    <country-flag :country="resource.country_code"></country-flag>
                  </v-flex>
                </v-layout>
              </v-flex>
            </v-layout>
          </v-card-text>
        </v-card>
      </v-flex>
    </v-flex>
  </v-layout>
</template>

<script>
import { make_unique_list } from "../../../utils/utils";

export default {
  name: "geoip",
  props: {
    plugin_results: Object
  },
  data: function() {
    return {};
  },
  computed: {
    resource: function() {
      let plugin_result = { ...this.plugin_results };
      return plugin_result;
    }
  }
};
</script>
```