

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


| [API интерфейсов. Версия 7](applicate.md) > [Работа с настройками ](adjstment.md) > [Интерфейс ISystemSettings ](isystemsettings.md) > [ISystemSettings - свойства ](isystemsettings_props.md) Language - Марка. Текст префикса | Scroll [ [ [ ](isystemsettings_modellocalcscreateinabsolutecs.md "К следующему разделу")](isystemsettings_props.md "На уровень выше")](isystemsettings_modelinverseindynamicselect.md "К предыдущему разделу") |
| --- | --- |
  
[Интерфейс...](isystemsettings.md)

Тип данных: BSTR

Синтаксис Automation:

| Language = Object.Language | Получить свойство ([* ](1.md)) |
| --- | --- |
| Language = Object.GetLanguage() | Получить свойство ([**](2.md)) |
  
Синтаксис COM:

| Object.get_Language( &Language ) | Получить свойство |
| --- | --- |
  
Примечание:

Свойство доступно только для чтения.

Список возможных значений свойства см. https://msdn.microsoft.com/ru-ru/library/ee825488(v=cs.20).aspx

В зависимости от текущего языка выбирается словарь (текстовый UNICOD-ный документ с расширением .dic). Имя файла для приложений формируется как имя файла приложения - подчеркивание - имя текущего языка.

Пример:

komlib_ru_RU.dic - словарь для русского языка

komlib_ru_EN.dic - словарь для английского языка.

Подразделы:

(отсутствуют)

© ООО «АСКОН-Системы проектирования», 2024. Все права защищены. | Единая телефонная линия: 8-800-700-00-78

  * СодержаниеСодержане
  * Указатель
  * Поиск



|  |  |  |  |  |  |  |
| --- | --- | --- | --- | --- | --- | --- | --- |