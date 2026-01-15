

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


| [API интерфейсов. Версия 7](applicate.md) > [Приложение ](ap1782828.md) > [Работа с Панелью свойств ](ap2037561.md) > [Интерфейс IPropertyControl ](ipropertycontrol.md) > [IPropertyControl - свойства ](ipropertycontrol_props.md) > [Интерфейс IPropertySpinEdit ](ipropertyspinedit.md) > [IPropertySpinEdit - свойства ](ipropertyspinedit_props.md) CheckState - Состояние опции | Scroll [ [ [ ](ipropertyspinedit_maxvalue.md "К следующему разделу")](ipropertyspinedit_props.md "На уровень выше")](ipropertyspinedit_props.md "К предыдущему разделу") |
| --- | --- |
  
[Интерфейс...](ipropertyspinedit.md)

Тип данных: состояние опции из перечисления [CheckStateEnum](checkstateenum.md).

Синтаксис Automation:

| CheckState = iObject.CheckState | Получить свойство ([* ](1.md)) |
| --- | --- |
| iObject.CheckState = CheckState | Установить свойство ([* ](1.md)) |
| CheckState = iObject.GetCheckState() | Получить свойство([**](2.md)) |
| iObject.SetCheckState (CheckState) | Установить свойство ([**](2.md)) |
  
Синтаксис COM:

| iObject->get_CheckState (&CheckState) | Получить свойство |
| --- | --- |
| iObject->put_CheckState (CheckState) | Установить свойство |
  
Примечание:

Это свойство влияет на состояние переключателя, если свойство [WithCheck](ipropertylist_withcheck.md) имеет значение TRUE, и на отображение текста в поле элемента управления, подробнее см. [CheckStateEnum](checkstateenum.md).

Подразделы:

(отсутствуют)

© ООО «АСКОН-Системы проектирования», 2024. Все права защищены. | Единая телефонная линия: 8-800-700-00-78

  * СодержаниеСодержане
  * Указатель
  * Поиск



|  |  |  |  |  |  |  |
| --- | --- | --- | --- | --- | --- | --- | --- |