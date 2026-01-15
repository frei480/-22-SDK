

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


| [API интерфейсов. Версия 7](applicate.md) > [Приложение ](ap1782828.md) > [Работа с Панелью свойств ](ap2037561.md) > [Интерфейс IPropertyControl1 ](ipropertycontrol1.md) > [IPropertyControl1 - методы ](ipropertycontrol1_metods.md) AddAdditionButton - Добавить дополнительную кнопку | Scroll [ [ [ ](ipropertycontrol1_addadditioncheckbutton.md "К следующему разделу")](ipropertycontrol1_metods.md "На уровень выше")](ipropertycontrol1_metods.md "К предыдущему разделу") |
| --- | --- |
  
[Интерфейс...](ipropertycontrol1.md)

Синтаксис Automation:

BOOL AddAdditionButton( long BtnID, VARIANT Bmp, BSTR Tips, BSTR IconFont );

Синтаксис COM:

HRESULT AddAdditionButton( long BtnID, VARIANT Bmp, BSTR Tips, BSTR IconFont, BOOL * Result );

Возвращаемое значение:

| TRUE | \- в случае успешного завершения, |
| --- | --- |
| FALSE | \- в случае неудачи. |
  
Входные параметры:

| BtnID | \- идентификатор кнопки, |
| --- | --- |
| Bmp | \- идентификатор иконки из шрифта или идентификатор картинки из ресурсов, |
| Tips | \- текст подсказки для кнопки, |
| IconFont | \- имя библиотечного шрифта. |
  
Подразделы:

(отсутствуют)

© ООО «АСКОН-Системы проектирования», 2024. Все права защищены. | Единая телефонная линия: 8-800-700-00-78

  * СодержаниеСодержане
  * Указатель
  * Поиск



|  |  |  |  |  |  |  |
| --- | --- | --- | --- | --- | --- | --- | --- |