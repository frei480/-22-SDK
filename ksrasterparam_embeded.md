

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


| [API интерфейсов. Версия 5](ag57940.md) > [Графический документ (Интерфейсы - ksDocument2D и IDocument2D) ](ksdocument2d.md) > [Интерфейсы параметров графических примитивов ](cd1743949.md) > [Растровая вставка (Интерфейс ksRasterParam) ](ksrasterparam.md) > [ksRasterParam - свойства ](ksrasterparam_props.md) embeded - Признак внедрения растра или ссылки на него | Scroll [ [ [ ](ksrasterparam_filename.md "К следующему разделу")](ksrasterparam_props.md "На уровень выше")](ksrasterparam_props.md "К предыдущему разделу") |
| --- | --- |
  
[Интерфейс...](ksrasterparam.md)

Тип данных:BOOL.

Значения свойства:

| TRUE | \- внедрять данные в объект, |
| --- | --- |
| FALSE | \- связывать объект с файлом-источником данных на диске. |
  
Синтаксис Automation:

| embeded = iRasterParam.embeded | Получить свойство ([* ](1.md)) |
| --- | --- |
| iRasterParam.embeded = embeded | Установить свойство ([* ](1.md)) |
| embeded = iRasterParam.GetEmbeded() | Получить свойство ([**](2.md)) |
| iRasterParam.SetEmbeded( embeded ) | Установить свойство ([**](2.md)) |
  
Примечание:

Значение FALSE в данный момент не используется (связь растрового объекта с файлом на диске в КОМПАС-ГРАФИК не реализована).

Подразделы:

(отсутствуют)

© ООО «АСКОН-Системы проектирования», 2024. Все права защищены. | Единая телефонная линия: 8-800-700-00-78

  * СодержаниеСодержане
  * Указатель
  * Поиск



|  |  |  |  |  |  |  |
| --- | --- | --- | --- | --- | --- | --- | --- |