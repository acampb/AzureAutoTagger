

# AzureAutoTagger

[![Implementar en Azure](https://aka.ms/deploytoazurebutton)](https://portal.azure.com/#create/Microsoft.Template/uri/https%3A%2F%2Fraw.githubusercontent.com%2Facampb%2FAzureAutoTagger%2Fmain%2Fazuredeploy.json)

Azure AutoTagger es una solución sin servidor ligera y de bajo costo que se puede implementar fácilmente en una suscripción de Azure. Una vez implementado, Azure AutoTagger supervisa los eventos `ResourceWriteSucess` dentro de la suscripción y activa una Función de Azure para aplicar automáticamente las etiquetas `LastModifiedTimestamp` y `LastModifiedBy`.

![autotagger](/images/autotagger.png)

* [**https://cloudlumberjack.com/posts/azureautotagger/**](https://cloudlumberjack.com/posts/azureautotagger/): Más detalles en una publicación de blog que describe la solución.

* [**https://github.com/acampb/AzureAutoTagger**](https://github.com/acampb/AzureAutoTagger): Contiene el código de la plantilla ARM para implementar la infraestructura y las asignaciones de roles en la suscripción

* [**https://github.com/acampb/AzureAutoTaggerFunction**](https://github.com/acampb/AzureAutoTaggerFunction): Contiene el código de PowerShell de la Función de Azure

![tagging](/images/tagging-spedup.gif)

## Implementación

> Importante: Debe contar con permisos de **Owner** en la suscripción donde intende implementar esta solución. La plantilla creará una identidad administrada y la asignará a los roles de `Reader` y `Tag Contributor`.

Utilice el botón **Implementar en Azure** para implementar fácilmente esta solución en una suscripción

[![Implementar en Azure](https://aka.ms/deploytoazurebutton)](https://portal.azure.com/#create/Microsoft.Template/uri/https%3A%2F%2Fraw.githubusercontent.com%2Facampb%2FAzureAutoTagger%2Fmain%2Fazuredeploy.json)

-- O --

1. Clona el repositorio de GitHub localmente

```shell
git clone https://github.com/acampb/AzureAutoTagger.git
```

2. Inicia una implementación de plantilla ARM con Azure PowerShell o Azure CLI

Azure PowerShell:

```powershell
New-AzDeployment -Location "East US" -TemplateFile ".\azuredeploy.json" -resourceGroupName "rg-autotagger" -Verbose
```

Azure CLI:

```python
az deployment create --location "West US" --template-file ".\azuredeploy.json" --parameters resourceGroupName=rg-autotagger
```
