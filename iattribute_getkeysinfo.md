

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


| [API интерфейсов. Версия 7](applicate.md) > [Документ ](doc.md) > [Атрибуты ](attribute.md) > [Интерфейс IAttribute ](iattribute.md) > [IAttribute - методы ](iattribute_methods.md) GetKeysInfo - Выдать информацию о ключах атрибута | Scroll [ [ [ ](iattribute_setcolumnkey.md "К следующему разделу")](iattribute_methods.md "На уровень выше")](iattribute_deleterow.md "К предыдущему разделу") |
| --- | --- |
  
[Интерфейс...](iattribute.md)

Синтаксис Automation:

BOOL GetKeysInfo( long* Key1,

long* Key2,

long* Key3,

long* Key4,

double* Numb );

Синтаксис COM:

HRESULT GetKeysInfo( long* Key1,

long* Key2,

long* Key3,

long* Key4,

double* Numb,

BOOL * Result );

Выходные параметры:

| Key1, Key2, Key3, Key4 | \- ключи атрибута, |
| --- | --- |
| Numb | \- уникальный номер атрибута. |
  
Возвращаемое значение:

| TRUE | \- в случае успешного завершения, |
| --- | --- |
| FALSE | \- в случае неудачи. |
  
Примечание:

Метод позволяет получить информацию о ключах атрибута.

Подразделы:

(отсутствуют)

© ООО «АСКОН-Системы проектирования», 2024. Все права защищены. | Единая телефонная линия: 8-800-700-00-78

  * СодержаниеСодержане
  * Указатель
  * Поиск



|  |  |  |  |  |  |  |
| --- | --- | --- | --- | --- | --- | --- | --- |