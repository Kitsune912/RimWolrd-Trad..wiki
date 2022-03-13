## Instalação (🪟 Windows)

### 1. Instalação
Vá a [este repositório](https://github.com/Aironsoft/RimTrans/releases/tag/v0.21.9.13) e baixe o 'Asset' "RimTrans-0.21.9.13.zip".

![image](https://user-images.githubusercontent.com/81825142/158067974-4cf995db-4b0f-4150-8a36-dec923c1fc10.png)

Para baixar, é apenas necessário um clique sobre o 'Asset'. Os arquivos serão encaminhados à pasta de 'Downloads' de seu navegador.

### 2. Configurações
Aperte "Windows" + "R", digite: "%AppData%" e clique em "OK".

![image](https://user-images.githubusercontent.com/81825142/158068122-7758adf3-5424-44a7-85cc-da0c7434bbc7.png)

Você será encaminhado à pasta "Roaming", onde deve localizar a pasta "RimTrans".

![image](https://user-images.githubusercontent.com/81825142/158068166-682d55f8-4053-4f9e-83e8-bd5c1b088fac.png)

Abra o arquivo "Settings.xaml" com um editor de texto qualquer e cole o texto abaixo no arquivo:

```<?xml version="1.0" encoding="utf-8"?>
<ResourceDictionary xmlns="http://schemas.microsoft.com/winfx/2006/xaml/presentation" xmlns:s="clr-namespace:System;assembly=mscorlib" xmlns:x="http://schemas.microsoft.com/winfx/2006/xaml">
  <s:Double x:Key="AddModWindowHeight">600</s:Double>
  <s:Boolean x:Key="Selected_English">False</s:Boolean>
  <WindowState x:Key="MainWindowState">Normal</WindowState>
  <s:String x:Key="WorkshopModsDir">C:\Program Files (x86)\Steam\steamapps\workshop\content\294100</s:String>
  <s:Double x:Key="OptionsWindowWidth">971</s:Double>
  <s:Double x:Key="OptionsWindowHeight">600</s:Double>
  <s:String x:Key="RimWorldInstallDir">C:\Program Files (x86)\Steam\steamapps\common\RimWorld</s:String>
  <s:Double x:Key="MainWindowWidth">1080</s:Double>
  <s:Double x:Key="MainWindowHeight">667</s:Double>
  <s:Boolean x:Key="Selected_PortugueseBrazilian">True</s:Boolean>
  <s:Double x:Key="AddModWindowWidth">971</s:Double>
</ResourceDictionary>
```

Caso suas configurações não sejam compatíveis, você deve alterar o seguinte:

* `<s:String x:Key="RimWorldInstallDir">C:\Program Files (x86)\Steam\steamapps\common\RimWorld</s:String>`

Insira a localização do RimWorld.

* `<s:String x:Key="WorkshopModsDir">C:\Program Files (x86)\Steam\steamapps\workshop\content\294100</s:String>`

Insira a localização das modificações do RimWorld.

## Utilização

![download](https://user-images.githubusercontent.com/81825142/158068388-3785079b-3da3-452c-8aaa-31aa06b06c47.png)