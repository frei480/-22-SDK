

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


| [API интерфейсов. Версия 5](ag57940.md) > [KompasObject - Интерфейс API КОМПАС ](kompasobject.md) > [KompasObject - методы ](kompasobject_methods.md) ksEditTextLine - Вызвать диалог редактирования сложноструктурированного текста | Scroll [ [ [ ](kompasobject_ksexecdialpredefinedtext.md "К следующему разделу")](kompasobject_methods.md "На уровень выше")](kompasobject_ksdrawkompastext.md "К предыдущему разделу") |
| --- | --- |
  
[Интерфейс..](kompasobject.md).

Аналог данного метода при использовании API экспортных функций - [ksEditTextLine](ksedittextline.md).

Синтаксис Automation:

BSTR ksEditTextLine (long HWindow, long* res, BSTR str);

Входные параметры:

| Hwindow | \- дескриптор окна, |
| --- | --- |
| str | \- входная строка текста. |
  
Выходные параметры:

| res | \- строка текста. |
| --- | --- |
  
Возвращаемое значение:

| 1 | \- выход из диалога по кнопке OK, |
| --- | --- |
| 0 | \- выход из диалога по кнопке Отмена. |
  
Подразделы:

(отсутствуют)

© ООО «АСКОН-Системы проектирования», 2024. Все права защищены. | Единая телефонная линия: 8-800-700-00-78

  * СодержаниеСодержане
  * Указатель
  * Поиск



|  |  |  |  |  |  |  |
| --- | --- | --- | --- | --- | --- | --- | --- |