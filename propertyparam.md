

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


| [Структуры параметров и константы](3d_define.md) > [Структуры параметров окна Свойства ](bk1844167.md) PropertyParam - Структура параметров свойства отображаемого в окне свойств | Scroll [ [ [ ](bk1803360.md "К следующему разделу")](bk1844167.md "На уровень выше")](bk1844167.md "К предыдущему разделу") |
| --- | --- |
  
| int | propertyType | Тип свойства из перечисления [ksObjectPropertyControlTypeEnum,](ksobjectpropertycontroltypeenum.md) |
| --- | --- | --- |
| int | propertyId; | Идентификатор свойства - используется для загрузки имени и параметров свойства из ресурсов, |
| HINSTANCE | propertyInstance; | Модуль ресурсов для загрузки параметров свойства (имя, список значений...), |
| LPOLESTR | displayPropertyName; | Отображаемое имя свойства (необязательное), |
| VARIANT | propertyValue; | Текущее значение, |
| double | propertyMinValue; | Минимальное значение, |
| double | propertyMaxValue; | Максимальное значение, |
| int | isDefCpyProp; | Будет отмечено для копирования, |
| int | enable; | Признак доступности для изменения, |
| int | emptyValue; | Значение не задано, |
| VARIANT | additionalData; | Дополнительные данные для свойства, |
| LPOLESTR | additionalText; | Дополнительный текст, |
| int | summList; | TRUE - объединять списки, FALSE - пересекать списки. |
  
Примечание:

Поля propertyType, propertyId и propertyInstance являются обязательными для заполнения. Остальные поля заполняются в зависимости от типа контрола.

Подразделы:

(отсутствуют)

© ООО «АСКОН-Системы проектирования», 2024. Все права защищены. | Единая телефонная линия: 8-800-700-00-78

  * СодержаниеСодержане
  * Указатель
  * Поиск



|  |  |  |  |  |  |  |
| --- | --- | --- | --- | --- | --- | --- | --- |