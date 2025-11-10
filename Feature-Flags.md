Feature flags are managed by the NPD `backend/` project, which uses [the `django-flags` library](https://cfpb.github.io/django-flags/) to store flag conditions and communicate current settings to the frontend.

## Adding a new feature flag

To add a new feature flag for the backend or frontend, first add it to the `FLAGS` setting in `backend/app/settings.py`.

```py
FLAGS = {
    'SEARCH_APP': [], # can see the search app at all

    'PROVIDER_LOOKUP': [], # can reach the provider lookup page
    'PROVIDER_LOOKUP_DETAILS': [], # can reach all details in the provider lookup page

    'ORGANIZATION_LOOKUP': [],
    'ORGANIZATION_LOOKUP_DETAILS': [],
}
```

Conditions can be added as part of the flag's condition array. For example, a flag that is true only for anonymous users would look like:


```py
FLAGS = {
    ...
    'ANONYMOUS_USER': [
        {"condition": "anonymous", "value": True}
    ],
}
```

Every flag included in `django.conf.settings.FLAGS` will be presented to the frontend through the `/api/frontend_settings` endpoint.

```js
// as of 2025-11-10
{
    "require_authentication": true,
    "user": {
        "username": "npd@cms.hhs.gov",
        "is_anonymous": false
    },
    "feature_flags": {
        "SEARCH_APP": true,
        "PROVIDER_LOOKUP": false,
        "PROVIDER_LOOKUP_DETAILS": false,
        "ORGANIZATION_LOOKUP": false,
        "ORGANIZATION_LOOKUP_DETAILS": false
    }
}
```

## Managing feature flag conditions

We use the Django administration portal to manage dynamic feature flag conditions in deployed environments.

_Finding flag states on the admin landing page:_

![feature flags on the admin landing page](./assets/django-admin-feature-flags.png)

_Listing current feature flag conditions:_

![listing current feature flags](./assets/flag-states-listing.png)

_Feature flag edtiting:_

![feature flag creation and editing form](./assets/flag-state-creation-and-editing.png)

### Conditions we use

`in_group`: This condition accepts a group name as a value. If the user is authenticated and part of the named group then the flag will be endabled.

`user`: this condition accepts a specific username. If the named user is signed in, the flag will be enabled.