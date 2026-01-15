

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


| [API интерфейсов. Версия 7](applicate.md) > [Документ ](doc.md) > [Окна документа ](ba1782194.md) > [Интерфейс IFrameTreesManager ](iframetreesmanager.md) > [IFrameTreesManager - методы ](iframetreesmanager_methods.md) AddTabEx - Добавить закладку | Scroll [ [ [ ](iframetreesmanager_removetab.md "К следующему разделу")](iframetreesmanager_methods.md "На уровень выше")](iframetreesmanager_addtab.md "К предыдущему разделу") |
| --- | --- |
  
[Интерфейс...](iframetreesmanager.md)

Синтаксис Automation:

LPDISPATCH AddTabEx( BSTR TabCaption, BSTR TreeCaption, BSTR OcxClassID, BOOL Active, PropertyManagerLayout Layout );

Синтаксис COM:

HRESULT AddTabEx( BSTR TabCaption, BSTR TreeCaption, BSTR OcxClassID, BOOL Active, PropertyManagerLayout Layout, IDispatch* * Result );

Возвращаемое значение:

|  | \- Указатель на интерфейс созданного ActiveX элемента. |
| --- | --- |
  
Входные параметры:

| tabCaption | \- имя закладки, |
| --- | --- |
| TreeCaption | \- заголовок дерева , |
| ocxProgID | \- ProgID - ActiveX элемента (ActiveX дерева); Например, «VCTree.VCTreeCtrl.1» - для создания дерева, из примеров SDK. см SDK\lib\VCTree.ocx, проект SDK\OCX\VCTree. Пример использования SDK\C++\Visualc\TestVCTree, |
| Active | \- активизировать закладку при создании, |
| Layout | \- умолчательное расположение. |
  
Примечание:

При повторном создании закладки она будет создана в том же положении, где ее разместил пользователь.

Подразделы:

(отсутствуют)

© ООО «АСКОН-Системы проектирования», 2024. Все права защищены. | Единая телефонная линия: 8-800-700-00-78

  * СодержаниеСодержане
  * Указатель
  * Поиск



|  |  |  |  |  |  |  |
| --- | --- | --- | --- | --- | --- | --- | --- |