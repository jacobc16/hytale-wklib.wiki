## getExternalData()
Gets external data from the store

## getWorld()
Gets the world from the external data in the store

## addComponent(component: ComponentType<EntityStore, T>)
Adds a new component without to the store

## ensureAndGetComponent(componentType: ComponentType<EntityStore, T>)
Adds a component to the store if its missing and gets the component

## getComponent(componentType: ComponentType<EntityStore, T>)
Gets the component from the store

## getComponent(componentId: String)
Gets the component by id when registered with Components.register