

## Please enable JavaScript to view this site.

# Справочная система SDK КОМПАС-3D

  * [Поделиться](javascript:hmWebHelp.closeTopNav\(\); "Share this Topic")
  * [Сайт АСКОН](https://ascon.ru/ "Сайт АСКОН")
  * КОМПАС-3D
    * [Видео](https://kompas.ru/publications/video "Видео")
    * [Статьи](https://kompas.ru/publications/articles/ "Статьи")
  * Ресурсы
    * [Форум](https://forum.ascon.ru/ "Форум пользователей")
    * [Поддержка](https://support.ascon.ru/request/ "Служба поддержки")
    * [ВКонтакте](https://vk.com/kompas_home "КОМПАС-3D ВКонтакте")
  * 


| [API интерфейсов. Версия 5](ag57940.md) > [Документ - модель (Интерфейсы - ksDocument3D, IDocument3D ) ](ksdocument3d.md) > [Компонент сборки (деталь или подсборка). Интерфейсы ksPart и IPart ](kspart.md) > [Объект Дерева построения (Интерфейсы ksFeature, IFeature) ](ksfeature.md) > [Массив внешних переменных (Интерфейсы ksVariableCollection, IVariableCollection) ](ksvariablecollection.md) > [Внешняя переменная (Интерфейсы ksVariable, IVariable) ](ksvariable.md) > [IVariable - методы ](ksvariable_methods.md) SetLink - Установить ссылку на переменную | Scroll [ [ [ ](ksattribute3dcollection.md "К следующему разделу")](ksvariable_methods.md "На уровень выше")](ksvariable_methods.md "К предыдущему разделу") |
| --- | --- |
  
[Интерфейс…](ksvariable.md)

Синтаксис Automation:

BOOL SetLink (BSTR doc,BSTR name);

Синтаксис COM:

BOOL SetLink (LPOLESTR doc,LPOLESTR name);

Входные параметры:

| Name | \- имя переменной, на которую будет сделана ссылка, |
| --- | --- |
| Doc | \- полный путь к документу, в котором лежит переменная с именем name. |
  
Возвращаемое значение:

| TRUE | \- в случае успешного завершения, |
| --- | --- |
| FALSE | \- в случае неудачи. |
  
Примечание:

Чтобы удалить установленную ссылку, необходимо задать следующие значения параметров:

name = NULL,

doc = NULL.

Подразделы:

(отсутствуют)

© ООО «АСКОН-Системы проектирования», 2024. Все права защищены. | Единая телефонная линия: 8-800-700-00-78

  * СодержаниеСодержане
  * Указатель
  * Поиск



|  |  |  |  |  |  |  |
| --- | --- | --- | --- | --- | --- | --- | --- |