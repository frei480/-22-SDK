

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


| [API интерфейсов. Версия 7](applicate.md) > [Приложение ](ap1782828.md) > [Интерфейс ISaveToPreviusParam7 ](isavetopreviusparam7.md) > [ISaveToPreviusParam7- методы ](isavetopreviusparam7_methods.md) AddOption - Добавить настройку конвертации с возможностью выбора варианта конвертации | Scroll [ [ [ ](isavetopreviusparam7_addwarning.md "К следующему разделу")](isavetopreviusparam7_methods.md "На уровень выше")](isavetopreviusparam7_methods.md "К предыдущему разделу") |
| --- | --- |
  
[Интерфейс...](isavetopreviusparam7.md)

Синтаксис Automation:

BOOL AddOption( BSTR UniqueId, BSTR OptionName, VARIANT Options, BSTR DefaultValue );

Синтаксис COM :

HRESULT AddOption( BSTR UniqueId, BSTR OptionName, VARIANT Options, BSTR DefaultValue, BOOL * Result );

Возвращаемое значение:

| TRUE | \- в случае успешного завершения. |
| --- | --- |
  
Входные параметры:

| UniqueId | \- уникальный идентификатор, |
| --- | --- |
| OptionName | \- отображаемое имя свойства, |
| Options | \- список возможных значений (массив строк SafeArray VT_ARRAY | VT_BSTR), |
| DefaultValue | \- базовое значение. |
  
Подразделы:

(отсутствуют)

© ООО «АСКОН-Системы проектирования», 2024. Все права защищены. | Единая телефонная линия: 8-800-700-00-78

  * СодержаниеСодержане
  * Указатель
  * Поиск



|  |  |  |  |  |  |  |
| --- | --- | --- | --- | --- | --- | --- | --- |