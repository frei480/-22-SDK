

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


| [API интерфейсов. Версия 7](applicate.md) > [Приложение ](ap1782828.md) > [Работа с Панелью свойств ](ap2037561.md) > [Интерфейс IPropertyControl1 ](ipropertycontrol1.md) > [IPropertyControl1 - методы ](ipropertycontrol1_metods.md) AddAdditionCheckButton - Добавить дополнительную кнопку (checkbox) | Scroll [ [ [ ](ipropertycontrol1_gethwnd.md "К следующему разделу")](ipropertycontrol1_metods.md "На уровень выше")](ipropertycontrol1_addadditionbutton.md "К предыдущему разделу") |
| --- | --- |
  
[Интерфейс...](ipropertycontrol1.md)

Синтаксис Automation:

BOOL AddAdditionCheckButton( long BtnID, VARIANT BmpChecked, VARIANT BmpUnChecked, VARIANT BmpUndefine, BSTR Tips, BSTR IconFont );

Синтаксис COM:

HRESULT AddAdditionCheckButton( long BtnID, VARIANT BmpChecked, VARIANT BmpUnChecked, VARIANT BmpUndefine, BSTR Tips, BSTR IconFont, BOOL * Result );

Возвращаемое значение:

| TRUE | \- в случае успешного завершения, |
| --- | --- |
| FALSE | \- в случае неудачи. |
  
Входные параметры:

| BtnID | \- идентификатор кнопки, |
| --- | --- |
| BmpChecked | \- идентификатор иконки из шрифта или идентификатор картинки из ресурсов для нажатого состояния, |
| BmpUnChecked | \- идентификатор иконки из шрифта или идентификатор картинки из ресурсов для отжатого состояния |
| BmpUndefine | \- идентификатор иконки из шрифта или идентификатор картинки из ресурсов для неопределенного состояния, |
| Tips | \- подсказка для кнопки, |
| IconFont | \- имя шрифта. |
  
Подразделы:

(отсутствуют)

© ООО «АСКОН-Системы проектирования», 2024. Все права защищены. | Единая телефонная линия: 8-800-700-00-78

  * СодержаниеСодержане
  * Указатель
  * Поиск



|  |  |  |  |  |  |  |
| --- | --- | --- | --- | --- | --- | --- | --- |