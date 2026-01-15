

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


| [API экспортных функций](export_function.md) > [Функции работы с файлами документов ](work_with_files_common.md) ksGetSelectedEmbodimentMarkingW - Возвращает обозначение исполнения, выбранное в диалоге выбора файла (ksSelectD3ModelW) | Scroll [ [ [ ](ksgetselectedembodimentadditionalnumber.md "К следующему разделу")](work_with_files_common.md "На уровень выше")](ksgetselectedembodimentmarking.md "К предыдущему разделу") |
| --- | --- |
  
Аналог данной функции при использовании Automation - метод [KompasObject::ksGetSelectedEmbodimentMarking](kompasobject_ksgetselectedembodimentmarking.md).

Синтаксис:

int LIB_FUNC ksGetSelectedEmbodimentMarkingW( LPWSTR marking,

unsigned int bufLen );

Входные параметры:

| bufLen | \- размер буфера marking в символах. |
| --- | --- |
  
Выходные параметры:

| marking | \- обозначение исполнения. |
| --- | --- |
  
Возвращаемое значение:

| 1 | \- в случае удачного завершения, |
| --- | --- |
| 0 | \- в случае неудачи. |
  
Примечание:

В диалоге выбора файла [ksSelectD3ModelW](ksselectd3modelw.md) может быть выбран также дополнительный номера, если он был создан в файле модели.

Получить выбранный дополнительный номер исполнения можно с помощью функции [ksGetSelectedEmbodimentAdditionalNumberW](ksgetselectedembodimentadditionalnumberw.md).

Подразделы:

(отсутствуют)

© ООО «АСКОН-Системы проектирования», 2024. Все права защищены. | Единая телефонная линия: 8-800-700-00-78

  * СодержаниеСодержане
  * Указатель
  * Поиск



|  |  |  |  |  |  |  |
| --- | --- | --- | --- | --- | --- | --- | --- |