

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


| [API экспортных функций](export_function.md) > [Функции работы с прикладной библиотекой ](cn1731963.md) > [Функции вывода на экран ](screen_output_fncts_common.md) ksInitFilePreviewFunc - Инициализировать адрес пользовательской функции просмотра пользовательского файла | Scroll [ [ [ ](ksinitfilepreviewfuncw.md "К следующему разделу")](screen_output_fncts_common.md "На уровень выше")](ksdrawslidefromfilew.md "К предыдущему разделу") |
| --- | --- |
  
[Пример...](ksinitfilepreviewfunc_example.md)

Аналог данной функции при использовании Automation - метод [ksDocument2D::ksInitFilePreviewFunc](ksdocument2d_ksinitfilepreviewfunc.md).

Синтаксис:

int ksInitFilePreviewFunc ( FilePreviewFuncCallBack func );

Входные параметры:

| func | \- пользовательская функция просмотра пользовательского файла. |
| --- | --- |
  
Возвращаемое значение:

| 1 | \- в случае успешного завершения, |
| --- | --- |
| 0 | \- в случае неудачи. |
  
См. также:

[FilePreviewFuncCallBack](filepreviewfunccallback.md)

Примечание:

1\. Если func вернет 1 - функция отрисовала файл, если 0 - функция не отрисовала файл, файл будет отрисовывать КОМПАС.

2\. При использовании Unicode следует использовать функцию [ksInitFilePreviewFuncW](ksinitfilepreviewfuncw.md).

Подразделы:

(отсутствуют)

© ООО «АСКОН-Системы проектирования», 2024. Все права защищены. | Единая телефонная линия: 8-800-700-00-78

  * СодержаниеСодержане
  * Указатель
  * Поиск



|  |  |  |  |  |  |  |
| --- | --- | --- | --- | --- | --- | --- | --- |