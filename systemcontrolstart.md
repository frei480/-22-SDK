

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


| [API экспортных функций](export_function.md) > [Функции работы с прикладной библиотекой ](cn1731963.md) > [Сервисные библиотечные функции ](serv_lib_func_common.md) SystemControlStart - Перейти под управление КОМПАС-ГРАФИК | Scroll [ [ [ ](systemcontrolstartw.md "К следующему разделу")](serv_lib_func_common.md "На уровень выше")](resultnull.md "К предыдущему разделу") |
| --- | --- |
  
[Пример...](systemcontrolstart_example.md)

Аналог данной функции при использовании Automation - метод [KompasObject::ksSystemControlStart](kompasobject_kssystemcontrolstart.md).

Синтаксис:

int SystemControlStart (char *menuCommand);

Входные параметры:

| menuCommand | \- указатель на строку, помещаемую в меню для возврата в библиотеку. |
| --- | --- |
  
Возвращаемое значение:

|  | \- [типы выхода из режима работы под управлением системы КОМПАС](stoptypes.md). |
| --- | --- |
  
Примечание:

1\. Библиотечная функция отдает управление КОМПАС-ГРАФИК для интерактивной доработки документа. Возврат в библиотечную функцию будет осуществлен после нажатия команды в меню Библиотеки, обозначенной строкой menuCommand.

Если строка не задана, то ей автоматически будет присвоено значение "Вернуться в библиотеку" (функция вернет scStoppedByMenuCommand).

2\. При использовании Unicode следует использовать функцию [SystemControlStartW](systemcontrolstartw.md).

Подразделы:

(отсутствуют)

© ООО «АСКОН-Системы проектирования», 2024. Все права защищены. | Единая телефонная линия: 8-800-700-00-78

  * СодержаниеСодержане
  * Указатель
  * Поиск



|  |  |  |  |  |  |  |
| --- | --- | --- | --- | --- | --- | --- | --- |