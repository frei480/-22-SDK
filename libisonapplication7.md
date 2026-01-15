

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


| [Создание прикладных библиотек ](libraries_create.md) > [Оформление прикладных библиотек типа DLL ](cr92212.md) > [Пример простейшей программы в среде VC++, оформленной в виде библиотеки КОМПАС ](simple_sample.md) > [Функции ](cr71826.md) LibIsOnApplication7 - Задать тип версии API, используемого библиотекой | Scroll [ [ [ ](libraryentry.md "К следующему разделу")](cr71826.md "На уровень выше")](librarynamew.md "К предыдущему разделу") |
| --- | --- |
  
Синтаксис для C/C++:

extern "C" int WINAPI __export LibIsOnApplication7();

Синтаксис для PASCAL:

function LibIsOnApplication7() : Integer; stdcall;

Возвращаемое значение:

| 1 | \- библиотека использует API версии 7, |
| --- | --- |
| 0 | \- библиотека использует API версии 5. |
  
Примечание:

Необязательный метод оформления библиотеки. Позволяет задать тип интерфейса, который будет передан библиотеке в параметре application метода [LibInterfaceNotifyEntry](libinterfacenotifyentry.md). Если метод в библиотеке не объявлен, то считается что библиотека использует API версии 5.

Подразделы:

(отсутствуют)

© ООО «АСКОН-Системы проектирования», 2024. Все права защищены. | Единая телефонная линия: 8-800-700-00-78

  * СодержаниеСодержане
  * Указатель
  * Поиск



|  |  |  |  |  |  |  |
| --- | --- | --- | --- | --- | --- | --- | --- |