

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


| [API экспортных функций](export_function.md) > [Функции работы с прикладной библиотекой ](cn1731963.md) > [Функции работы с базами данных ](db_obj_fncts_common.md) DisconnectDB - Отсоединить блок заголовка от базы данных | Scroll [ [ [ ](dostatement.md "К следующему разделу")](db_obj_fncts_common.md "На уровень выше")](deletedb.md "К предыдущему разделу") |
| --- | --- |
  
[Пример...](func_rab_s_bases_example.md)

Аналог данной функции при использовании Automation - метод [ksDataBaseObject::ksDisconnectDB](ksdatabaseobject_ksdisconnectdb.md).

Синтаксис:

int DisconnectDB(reference bd);

Входной параметр:

| bd | \- указатель на блок заголовка, созданный при помощи функции [CreateDB](createdb.md). |
| --- | --- |
  
Возвращаемое значение:

| 1 | \- в случае успешного завершения, |
| --- | --- |
| 0 | \- в случае неудачи. |
  
Примечание:

При удалении блока заголовка (функция [DeleteDB](deletedb.md)) отсоединение выполняется автоматически, поэтому использовать ее рекомендуется только при переопределении базы данных.

Подразделы:

(отсутствуют)

© ООО «АСКОН-Системы проектирования», 2024. Все права защищены. | Единая телефонная линия: 8-800-700-00-78

  * СодержаниеСодержане
  * Указатель
  * Поиск



|  |  |  |  |  |  |  |
| --- | --- | --- | --- | --- | --- | --- | --- |