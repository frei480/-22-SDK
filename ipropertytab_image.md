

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


| [API интерфейсов. Версия 7](applicate.md) > [Приложение ](ap1782828.md) > [Работа с Панелью свойств ](ap2037561.md) > [Интерфейс IPropertyTab ](ipropertytab.md) > [IPropertyTab - свойства ](ipropertytab_props.md) Image - Растровый рисунок на вкладке | Scroll [ [ [ ](ipropertytab_propertycontrols.md "К следующему разделу")](ipropertytab_props.md "На уровень выше")](ipropertytab_expanded.md "К предыдущему разделу") |
| --- | --- |
  
Функция не поддерживается

[Интерфейс...](ipropertytab.md)

Тип данных: VARIANT (long или BSTR).

Значения свойства:

| HINSTANCE (тип значения long) | \- полный путь к файлу (тип значения BSTR) dll модуля в котором находятся все необходимые ресурсы. |
| --- | --- |
  
Синтаксис Automation:

| Image = iObject.Image | Получить свойство ([* ](1.md)) |
| --- | --- |
| iObject.Image = Image | Установить свойство ([* ](1.md)) |
| Image = iObject.GetImage() | Получить свойство([**](2.md)) |
| iObject.SetImage(Image) | Установить свойство ([**](2.md)) |
  
Синтаксис COM:

| iObject->get_Image(&Image) | Получить свойство |
| --- | --- |
| iObject->put_Image(Image) | Установить свойство |
  
Примечание:

Свойство позволяет получить или установить битмап на закладке.

Битмап можно задать в виде идентификатора в файле ресурсов (тип данных long) или полного пути к bmp-файлу значка (тип данных BSTR).

Подразделы:

(отсутствуют)

© ООО «АСКОН-Системы проектирования», 2024. Все права защищены. | Единая телефонная линия: 8-800-700-00-78

  * СодержаниеСодержане
  * Указатель
  * Поиск



|  |  |  |  |  |  |  |
| --- | --- | --- | --- | --- | --- | --- | --- |