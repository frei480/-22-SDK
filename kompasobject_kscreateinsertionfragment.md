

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


| [API интерфейсов. Версия 5](ag57940.md) > [KompasObject - Интерфейс API КОМПАС ](kompasobject.md) > [KompasObject - методы ](kompasobject_methods.md) ksCreateInsertionFragment - Создать вставку фрагмента | Scroll [ [ [ ](ag163509.md "К следующему разделу")](kompasobject_methods.md "На уровень выше")](kompasobject_ksconvertlangwindowex2.md "К предыдущему разделу") |
| --- | --- |
  
[Интерфейс...](kompasobject.md)

Синтаксис Automation:

int LIB_FUNC ksCreateInsertionFragment( char * fileName );

Входные параметры:

| fileName | \- полное имя файла фрагмента. |
| --- | --- |
  
Возвращаемое значение:

| 1 | \- в случае удачи. |
| --- | --- |
  
Примечание:

Допускается fileName следующего вида: "c:\\_f\gr\lib1.lfr|детали|литье|фланец", где:

•c:\\_f\gr\lib1.lfr - имя файла библиотеки фрагментов,

•|детали|литье|- разделы, подразделы внутри библиотеки фрагментов,

•фланец - имя фрагмента.

Функция запускает процесс вставки фрагмента из файла. Функция не ждет завершения процесса вставки.

Подразделы:

(отсутствуют)

© ООО «АСКОН-Системы проектирования», 2024. Все права защищены. | Единая телефонная линия: 8-800-700-00-78

  * СодержаниеСодержане
  * Указатель
  * Поиск



|  |  |  |  |  |  |  |
| --- | --- | --- | --- | --- | --- | --- | --- |