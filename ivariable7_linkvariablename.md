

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


| [API интерфейсов. Версия 7](applicate.md) > [Документ ](doc.md) > [Переменные ](ba1859837.md) > [Интерфейс IVariable7 ](ivariable7.md) > [IVariable7 - свойства ](ivariable7_props.md) LinkVariableName - Имя переменной, на которую сделана ссылка | Scroll [ [ [ ](ivariable7_lowdeviation.md "К следующему разделу")](ivariable7_props.md "На уровень выше")](ivariable7_linkembodimentindex.md "К предыдущему разделу") |
| --- | --- |
  
[Интерфейс...](ivariable7.md)

Тип данных: BSTR

Синтаксис Automation:

| LinkVariableName = Object.LinkVariableName | Получить свойство ([* ](1.md)) |
| --- | --- |
| LinkVariableName = Object.GetLinkVariableName() | Получить свойство ([**](2.md)) |
  
Синтаксис COM:

| Object.get_LinkVariableName( &LinkVariableName ) | Получить свойство |
| --- | --- |
  
Свойство позволяет получить имя переменной, на которую сделана ссылка.

Примечание:

Свойство доступно только для чтения.

Переменная может ссылаться на переменную из другого документа.

Ссылка формируется из имени документа [IVariable7::LinkDocumentName](ivariable7_linkdocumentname.md) и имени переменной.

Ссылку можно создать с помощью функции [IVariable7::SetLink](ivariable7_setlink.md).

Подразделы:

(отсутствуют)

© ООО «АСКОН-Системы проектирования», 2024. Все права защищены. | Единая телефонная линия: 8-800-700-00-78

  * СодержаниеСодержане
  * Указатель
  * Поиск



|  |  |  |  |  |  |  |
| --- | --- | --- | --- | --- | --- | --- | --- |