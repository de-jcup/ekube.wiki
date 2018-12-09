# Welcome to the EKube wiki!

**Attention:** Currently the project is on a early development state and is marked as `Alpha`.
But all actions are read only so you can test the plugin without harming your cluster...

# About EKube
What is EKube?

I am sometimes a little bit frustrated when using `kubectl` - getting lost in configurations... and
wanted a eclipse integration showing an overview of the most relevant parts. For more details etc. `kubectl` 
shall be still the tool of choice.

It uses [fabric8io kubernetes client](https://github.com/fabric8io/kubernetes-client) to gather information.

# Features
- connect to a context defined in a kuberenetes config file
  (location of kube config file is configurable)
- `Kubernetes Explorer` view 
  - show tree containing
    - used context
    - namespace(s)
       - services
       - deployments
       - pods
       - nodes
       - networks
       - config maps
       - secrets
       - volumes
  - refresh actions on dedicated tree elements
  - double click on parts containing metainformation will be shown as a temporary YAML file inside yaml editor
  - secrets _(undeployed, comes with v0.4.0)_ have own context menu action to show 
    keys with decoded base64 content
  - deployments, pods with problems are shown with error markers
  - locked/unaccessible elements are shown with lock icon
  - get lock tails form pods
    (shows log inside eclipse editor associated with .log files)