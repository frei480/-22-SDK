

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


| [API экспортных функций](export_function.md) > [Функции работы с файлами документов ](work_with_files_common.md) ksSelectD3ModelW - Выбрать из списка открытых или из файла модели. Unicode | Scroll [ [ [ ](ksgetselectedembodimentmarking.md "К следующему разделу")](work_with_files_common.md "На уровень выше")](ksselectd3model.md "К предыдущему разделу") |
| --- | --- |
  
Аналог данной функции при использовании Automation - метод [KompasObject::ksSelectD3Model](kompasobject_ksselectd3model.md).

Синтаксис:

int LIB_FUNC ksSelectD3Model( LPWSTR name,

unsigned int bufLen,

bool onlyDetail,

bool showAddNum );

Входные параметры:

| bufLen | \- размер буфера name в символах, |
| --- | --- |
| onlyDetail | \- только детали, |
| showAddNum | \- отображать комбобокс выбора дополнительного номера. |
  
Выходные параметры:

| name | \- имя файла. |
| --- | --- |
  
Возвращаемое значение:

| 1 | \- в случае удачного завершения, |
| --- | --- |
| 0 | \- в случае неудачи. |
  
Примечание:

В диалоге выбора файла могут быть выбраны также обозначение исполнения и дополнительный номер исполнения, если они были созданы в файле модели.

Получить выбранное обозначение исполнения можно с помощью функции [ksGetSelectedEmbodimentMarkingW](ksgetselectedembodimentmarkingw.md).

Получить выбранный дополнительный номер исполнения можно с помощью функции [ksGetSelectedEmbodimentAdditionalNumberW](ksgetselectedembodimentadditionalnumberw.md).

Подразделы:

(отсутствуют)

© ООО «АСКОН-Системы проектирования», 2024. Все права защищены. | Единая телефонная линия: 8-800-700-00-78

  * СодержаниеСодержане
  * Указатель
  * Поиск



|  |  |  |  |  |  |  |
| --- | --- | --- | --- | --- | --- | --- | --- |