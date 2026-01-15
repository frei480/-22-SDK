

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


| [API интерфейсов. Версия 7](applicate.md) > [Документ ](doc.md) > [Базовые интерфейсы ](ba1711015.md) > [Интерфейс IKompasDocument1 ](ikompasdocument1.md) > [IKompasDocument1 - свойства ](ikompasdocument1_props.md) OpenVersion - Версия файла, с которой документ был сохранен | Scroll [ [ [ ](ikompasdocument1_organization.md "К следующему разделу")](ikompasdocument1_props.md "На уровень выше")](ikompasdocument1_objectsbyattr.md "К предыдущему разделу") |
| --- | --- |
  
[Интерфейс...](ikompasdocument1.md)

Тип данных: long

Синтаксис Automation:

| OpenVersion = Object.OpenVersion | Получить свойство ([* ](1.md)) |
| --- | --- |
| OpenVersion = Object.GetOpenVersion() | Получить свойство ([**](2.md)) |
  
Синтаксис COM:

| Object.get_OpenVersion( &OpenVersion ) | Получить свойство |
| --- | --- |
  
Примечание:

Свойство доступно только для чтения

Свойство возвращает номер версии Компас, с которой документ был сохранен последний раз в случае открытия документа с диска.

Если документ сохранен в официальных версиях дистрибутива Компас, свойство вернет значение из перечисления [ksSaveDocumentVersionEnum](kssavedocumentversionenum.md).

Если документ сохранен в промежуточных версиях, может вернуться числовая версия потока.

Подразделы:

(отсутствуют)

© ООО «АСКОН-Системы проектирования», 2024. Все права защищены. | Единая телефонная линия: 8-800-700-00-78

  * СодержаниеСодержане
  * Указатель
  * Поиск



|  |  |  |  |  |  |  |
| --- | --- | --- | --- | --- | --- | --- | --- |