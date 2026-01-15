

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


| [API интерфейсов. Версия 7](applicate.md) > [Конвертер файлов КОМПАС ](conv.md) > [Интерфейс IRasterConvertParameters ](irasterconvertparameters.md) > [IRasterConvertParameters - свойства ](irasterconvertparameters_propers.md) ResultArrayBytes - Результат сохранения в растр в виде массива байт | Scroll [ [ [ ](irasterconvertparameters_returnresultasarraybytes.md "К следующему разделу")](irasterconvertparameters_propers.md "На уровень выше")](irasterconvertparameters_resolution.md "К предыдущему разделу") |
| --- | --- |
  
[Интерфейс...](irasterconvertparameters.md)

Тип данных: VARIANT

Синтаксис Automation:

| ResultArrayBytes = Object.ResultArrayBytes | Получить свойство ([* ](1.md)) |
| --- | --- |
| Object.ResultArrayBytes = ResultArrayBytes | Установить свойство ([* ](1.md)) |
| ResultArrayBytes = Object.GetResultArrayBytes() | Получить свойство ([**](2.md)) |
| Object.SetResultArrayBytes( ResultArrayBytes ) | Установить свойство ([**](2.md)) |
  
Синтаксис COM:

| Object.get_ResultArrayBytes( &ResultArrayBytes ) | Получить свойство, |
| --- | --- |
| Object.put_ResultArrayBytes( ResultArrayBytes ) | Установить свойство |
  
Примечание:

Для одностраничного растра возвращается массив байт VT_ARRAY | VT_UI1.

Для многостраничного растра возвращается массив VT_ARRAY | VT_VARIANT - каждая страница добавляется отдельным элементом в массив в виде массива байт VT_ARRAY | VT_UI1.

Подразделы:

(отсутствуют)

© ООО «АСКОН-Системы проектирования», 2024. Все права защищены. | Единая телефонная линия: 8-800-700-00-78

  * СодержаниеСодержане
  * Указатель
  * Поиск



|  |  |  |  |  |  |  |
| --- | --- | --- | --- | --- | --- | --- | --- |