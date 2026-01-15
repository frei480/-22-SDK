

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


| [API экспортных функций](export_function.md) > [Функции работы с прикладной библиотекой ](cn1731963.md) > [Функции работы с базами данных ](db_obj_fncts_common.md) FreeStatement - Освободить запрос базы данных | Scroll [ [ [ ](getcolumnname.md "К следующему разделу")](db_obj_fncts_common.md "На уровень выше")](endrelation.md "К предыдущему разделу") |
| --- | --- |
  
[Пример...](func_rab_s_bases_example.md)

Аналог данной функции при использовании Automation - метод [ksDataBaseObject::ksFreeStatement](ksdatabaseobject_ksfreestatement.md).

Синтаксис:

int FreeStatement (reference bd, reference rel, unsigned short int fOption);

Входные параметры:

| bd | \- указатель на объект БД, |
| --- | --- |
| rel | \- указатель на отношение, |
| fOption | \- тип освобождения. |
  
Возвращаемое значение:

| 1 | \- в случае успешного завершения, |
| --- | --- |
| 0 | \- в случае неудачи. |
  
Примечание:

Происходит освобождение памяти, отведенной для буфера записи функцией [Relation](relation.md). Параметр fOption имеет значение при работе через ODBC-интерфейс и означает тип освобождения (описан в помощи модуля ODBC).

Подразделы:

(отсутствуют)

© ООО «АСКОН-Системы проектирования», 2024. Все права защищены. | Единая телефонная линия: 8-800-700-00-78

  * СодержаниеСодержане
  * Указатель
  * Поиск



|  |  |  |  |  |  |  |
| --- | --- | --- | --- | --- | --- | --- | --- |