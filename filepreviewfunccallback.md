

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


| [API экспортных функций](export_function.md) > [Функции работы с прикладной библиотекой ](cn1731963.md) > [Функции вывода на экран ](screen_output_fncts_common.md) FilePreviewFuncCallBack - Прототип функции обратной связи для функций выбора файлов | Scroll [ [ [ ](filepreviewfunccallbackw.md "К следующему разделу")](screen_output_fncts_common.md "На уровень выше")](errorw.md "К предыдущему разделу") |
| --- | --- |
  
[Пример...](ksinitfilepreviewfunc_example.md)

Синтаксис:

typedef int ( WINAPI *FilePreviewFuncCallBack )( HWND HWindow, char * fileName );

Входные параметры:

| HWindow | \- дескриптор окна просмотра, |
| --- | --- |
| fileName | \- файл, который нужно показать в окне просмотра. |
  
Возвращаемое значение:

| 1 | \- если файл отрисован, |
| --- | --- |
| 0 | \- если файл не отрисован. |
  
См. также:

[ksInitFilePreviewFunc](ksinitfilepreviewfunc.md)

Примечание.

При использовании Unicode следует использовать функцию [FilePreviewFuncCallBackW](filepreviewfunccallbackw.md).

Подразделы:

(отсутствуют)

© ООО «АСКОН-Системы проектирования», 2024. Все права защищены. | Единая телефонная линия: 8-800-700-00-78

  * СодержаниеСодержане
  * Указатель
  * Поиск



|  |  |  |  |  |  |  |
| --- | --- | --- | --- | --- | --- | --- | --- |