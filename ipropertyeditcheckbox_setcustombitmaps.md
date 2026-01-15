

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


| [API интерфейсов. Версия 7](applicate.md) > [Приложение ](ap1782828.md) > [Работа с Панелью свойств ](ap2037561.md) > [Интерфейс IPropertyEditCheckBox ](ipropertyeditcheckbox.md) > [IPropertyEditCheckBox - методы ](ipropertyeditcheckbox_methods.md) SetCustomBitmaps - Установить собственное изображение кнопки в разных состояниях | Scroll [ [ [ ](ipropertypreviewtext.md "К следующему разделу")](ipropertyeditcheckbox_methods.md "На уровень выше")](ipropertyeditcheckbox_methods.md "К предыдущему разделу") |
| --- | --- |
  
[Интерфейс...](ipropertyeditcheckbox.md)

Синтаксис Automation:

void SetCustomBitmaps( VARIANT IdUnchecked,

VARIANT IdChecked,

VARIANT IdIndeterminate,

VARIANT HInstance );

Синтаксис COM:

HRESULT SetCustomBitmaps( VARIANT IdUnchecked,

VARIANT IdChecked,

VARIANT IdIndeterminate,

VARIANT HInstance,

void * Result );

Возвращаемое значение:

| TRUE | \- в случае успешного завершения, |
| --- | --- |
| FALSE | \- в случае неудачи. |
  
Входные параметры:

| IdUnchecked | \- значок ненажатого состояния, |
| --- | --- |
| IdChecked | \- значок нажатого состояния, |
| IdIndeterminate | \- значок неопределенного состояния, |
| HInstance | \- dll-модуль с ресурсами значков. |
  
Примечания:

1\. Значки могут быть заданы в виде идентификаторов в ресурсе dll-модуля (тип данных long) или в виде полного пути к bmp-файлу значка (тип данных BSTR). Обязательным является задание значка для ненажатого состояния idUnchecked, остальные могут быть не заданы.

2\. Все значения переменных должны быть одного типа (или long, или BSTR).

3\. Если значки задаются в виде идентификатора, то обязательно должен быть задан dll-модуль, в ресурсах которого лежат эти значки. Модуль с ресурсами значков hInstance может быть задан в виде HINSTANCE (тип значения long) или полного пути к файлу (тип значения BSTR) dll-модуля.

Подразделы:

(отсутствуют)

© ООО «АСКОН-Системы проектирования», 2024. Все права защищены. | Единая телефонная линия: 8-800-700-00-78

  * СодержаниеСодержане
  * Указатель
  * Поиск



|  |  |  |  |  |  |  |
| --- | --- | --- | --- | --- | --- | --- | --- |