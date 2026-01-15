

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


| [Компиляция библиотек](compiling_libraries.md) Delphi | Scroll [ [ [ ](compiling_delphi_automation.md "К следующему разделу")](compiling_libraries.md "На уровень выше")](compiling_builder_c_automation.md "К предыдущему разделу") |
| --- | --- |
  
Замените файлы LibTool.pas, LIBdb.pas, LDefin.pas, LDefin2D.pas, LDefin3D.pas на новые.  Возможность компиляции 64-разрядных библиотек есть в Embarcadero RAD Studio XE2 и выше.  При компиляции под x64 не работает директива __pascal.  Требуется изменение функций. Критично для функций, имеющих более одного параметра. Требуется разворот параметров функций.

Старый вариант:

function CallBackP( _dynamic : Integer; // Признак динамического процесса phantom : Pointer; // Фантом info : PRequestInfo; // Параметры запроса var angl, y, x : Double; // Параметры запроса com : integer ) : Integer; pascal ; // Номер команды

Новый вариант:

function CallBackP( com : integer; var x, y, angl : Double; // Координаты курсора info : PRequestInfo; // Параметры запроса phantom : Pointer; // Фантом _dynamic : Integer // Признак динамического процесса ) : Integer; stdcall; // Номер команды

Классы string и TString стали Unicod-ными, указатель PChar также стал Unicod-ным.  Требуется замена на использование AnsiString и PАnsiChar. Рекомендуется выполнить перевод библиотеки на использование Unicod-ных аналогов структур и функций. При выполнении перевода рекомендуется использование Unicod-ных классов строк WideString и указателя на строку PWideChar.

© ООО «АСКОН-Системы проектирования», 2024. Все права защищены. | Единая телефонная линия: 8-800-700-00-78

  * СодержаниеСодержане
  * Указатель
  * Поиск



|  |  |  |  |  |  |  |
| --- | --- | --- | --- | --- | --- | --- | --- |