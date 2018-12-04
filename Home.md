# Welcome to the ekube wiki!

**Attention:** Currently the project is on a early development state and is marked as `Alpha`.
But all actions are read only so you can test the plugin without harming your cluster...

# About EKube
What is EKube?

I am sometimes a little bit frustrated when using `kubectl` - getting lost in configurations... and
wanted a eclipse integration showing an overview of the most relevant parts. For more details etc. `kubectl` 
shall be still the tool of choice.

It uses [fabric8io kubernetes client](https://github.com/fabric8io/kubernetes-client) to gather information.

# Features
- connect to context defined in kubectl
- configure location of kube config file
- Kubernetes Explorer view show tree containing most relevant parts (context,namespace,services,pods,network,configmaps,volumes)
- double click on parts containing meta information shows them inside yaml editor

## Planned
Also - at least for a selected namespace - there shall be the possiblity to generate a plantuml overview for the namespace
(which pod has which node, how many replicas etc.)