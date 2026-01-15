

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


| [API интерфейсов. Версия 7](applicate.md) > [Документ ](doc.md) > [Свойства ](ba1946975.md) > [Интерфейс IProperty ](iproperty.md) > [IProperty - методы ](iproperty_methods.md) SetValueRange - Установить новые ограничения на значение | Scroll [ [ [ ](iproperty_viewedit.md "К следующему разделу")](iproperty_methods.md "На уровень выше")](iproperty_delete.md "К предыдущему разделу") |
| --- | --- |
  
[Интерфейс...](iproperty.md)

Синтаксис Automation:

BOOL SetValueRange( VARIANT MinVal, VARIANT MaxVal );

Синтаксис COM:

HRESULT SetValueRange( VARIANT MinVal, VARIANT MaxVal, BOOL * PVal);

Входные параметры:

| MinVal | \- минимальное значение, |
| --- | --- |
| MaxVal | \- максимальное значение. |
  
Возвращаемое значение:

| TRUE | \- в случае успешного завершения, |
| --- | --- |
| FALSE | \- в случае неудачи. |
  
Примечание:

Для свойства с типом данных:

•ksPropertyDataTypeDouble значение должно иметь тип VT_R8,

•ksPropertyDataTypeLong значение должно иметь тип VT_I4,

•ksPropertyDataTypeString значение должно иметь тип VT_BSTR.

Подразделы:

(отсутствуют)

© ООО «АСКОН-Системы проектирования», 2024. Все права защищены. | Единая телефонная линия: 8-800-700-00-78

  * СодержаниеСодержане
  * Указатель
  * Поиск



|  |  |  |  |  |  |  |
| --- | --- | --- | --- | --- | --- | --- | --- |