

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


| [API интерфейсов. Версия 5](ag57940.md) > [Интерфейсы работы с библиотеками ](ck1750127.md) > [Библиотека моделей (Интерфейсы ksModelLibrary и IModelLibrary ) ](ksmodellibrary.md) > [ksModelLibrary - методы ](ksmodellibrary_methods.md) CheckModelLibrary - Проверить, открыта ли указанная библиотека моделей | Scroll [ [ [ ](ksmodellibrary_choicemodelfromlib.md "К следующему разделу")](ksmodellibrary_methods.md "На уровень выше")](ksmodellibrary_addd3documenttolibrary.md "К предыдущему разделу") |
| --- | --- |
  
Функция не поддерживается

[Интерфейс...](ksmodellibrary.md)

Синтаксис Automation:

long CheckModelLibrary (BSTR libName,

BOOL possibleMessage);

Синтаксис COM:

long CheckModelLibrary (LPOLESTR libName,

BOOL possibleMessage);

Входные параметры:

| libName | \- имя файла библиотеки моделей, |
| --- | --- |
| possibleMessage | \- признак, показывающий, нужно ли выдать сообщение об открытии библиотеки: TRUE - сообщение выдается, FALSE - сообщение не выдается. |
  
Возвращаемое значение:

| 1 | \- библиотека открыта (успешное завершение), |
| --- | --- |
| 0 | \- библиотека закрыта. |
  
Подразделы:

(отсутствуют)

© ООО «АСКОН-Системы проектирования», 2024. Все права защищены. | Единая телефонная линия: 8-800-700-00-78

  * СодержаниеСодержане
  * Указатель
  * Поиск



|  |  |  |  |  |  |  |
| --- | --- | --- | --- | --- | --- | --- | --- |