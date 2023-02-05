Welcome to the agnos-rest-api wiki!

-----
```
Document {
  design: #Design,
  envs: [#Environment]
}

Design {
  components,
  connections
}

Environment {
  title,
  provider: #Provider,
  forms: {
    [component id]: {
      resource/provision: #Provider#resource,
      form,
    }
  }
}

Provider {
  icon,
  title,
  provision: "https://url.com" | "agnos://functions/id",
  response_type: "file" | "URL",
  #component_resource_map: {
  #  [component type/name]: [#resource]
  #},
  resources: {
    [resource name/id]: {
      components: [""], # the component IDs
    }
  },
}
```