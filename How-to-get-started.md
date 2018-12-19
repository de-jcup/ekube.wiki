# Install by eclipse marketplace
Install from eclipse marketpalce at https://marketplace.eclipse.org/content/ekube or install per drag and drop :

[![Drag to your running Eclipse* workspace. *Requires Eclipse Marketplace Client](https://marketplace.eclipse.org/sites/all/themes/solstice/public/images/marketplace/btn-install.png)](http://marketplace.eclipse.org/marketplace-client-intro?mpc_install=4389071 "Drag to your running Eclipse* workspace. *Requires Eclipse Marketplace Client")

# Connect to wanted kubernetes context
- you need a well configured KubeConfig file
- open the "Kubernetes explorer view"
- (change 0.1.0 to 0.2.0: green marked "Connect to kubernetes" button inside the toolbar was removed)
- click on "switch context" toolbar item and a context selection dialog appears. Select your wanted context and press OK
![screenshot1](https://user-images.githubusercontent.com/11644753/49035027-e4828880-f1b3-11e8-9386-50f88da15bfd.png)
- now the selected context defined in kubeconfig file will be shown in kubernetes explorer
- switching context in ekube DOES NEVER change kubeconfig file. so when using kubectl at console you got still the 
  setup from console and no changes!

# Show details as yaml
Just doubleclick on an element which supports meta informatino - e.g. a `Service` or a `Pod`. Your editor associated
with `.yaml` files will open a temporary yaml presentation.

If you have no yaml editor installed you can install https://marketplace.eclipse.org/content/yaml-editor 

# Show secret content
Use context action on a secret as shown in next picture:
![screenshot about showing secret data base64 decoded](https://user-images.githubusercontent.com/11644753/50212267-e71f6a80-037a-11e9-87ec-a2756707bb12.png)