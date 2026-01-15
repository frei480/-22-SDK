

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


| [API экспортных функций](export_function.md) > [Функции работы с файлами документов ](work_with_files_common.md) ksGetSelectedEmbodimentAdditionalNumber - Возвращает дополнительный номер исполнения, выбранного в диалоге выбора файла (ksSelectD3Model) | Scroll [ [ [ ](ksgetselectedembodimentadditionalnumberw.md "К следующему разделу")](work_with_files_common.md "На уровень выше")](ksgetselectedembodimentmarkingw.md "К предыдущему разделу") |
| --- | --- |
  
Аналог данной функции при использовании Automation - метод [KompasObject::ksGetSelectedEmbodimentMarking](kompasobject_ksgetselectedembodimentmarking.md).

Синтаксис:

int LIB_FUNC ksGetSelectedEmbodimentAdditionalNumber( char *additionalNumber,

unsigned int bufLen );

Входные параметры:

| bufLen | \- размер буфера marking в символах. |
| --- | --- |
  
Выходные параметры:

| additionalNumber | \- дополнительный номер исполнения. |
| --- | --- |
  
Возвращаемое значение:

| 1 | \- в случае удачного завершения, |
| --- | --- |
| 0 | \- в случае неудачи. |
  
Примечание:

В диалоге выбора файла [ksSelectD3Model](ksselectd3model.md) может быть выбрано также обозначение исполнения, если оно было создано в файле модели.

Получить выбранное обозначение исполнения можно с помощью функции [ksGetSelectedEmbodimentMarking](ksgetselectedembodimentmarking.md).

Подразделы:

(отсутствуют)

© ООО «АСКОН-Системы проектирования», 2024. Все права защищены. | Единая телефонная линия: 8-800-700-00-78

  * СодержаниеСодержане
  * Указатель
  * Поиск



|  |  |  |  |  |  |  |
| --- | --- | --- | --- | --- | --- | --- | --- |