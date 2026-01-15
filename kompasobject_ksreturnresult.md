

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


| [API интерфейсов. Версия 5](ag57940.md) > [KompasObject - Интерфейс API КОМПАС ](kompasobject.md) > [KompasObject - методы ](kompasobject_methods.md) > [Методы вывода на экран ](ag91931.md) ksReturnResult - Получить результат работы библиотеки | Scroll [ [ [ ](kompasobject_ksslidebackground.md "К следующему разделу")](ag91931.md "На уровень выше")](kompasobject_ksmessageboxresult.md "К предыдущему разделу") |
| --- | --- |
  
[Интерфейс...](kompasobject.md)

Аналог данного метода при использовании API экспортных функций - [ReturnResult](returnresult.md).

Синтаксис Automation:

long ksReturnResult();

Возвращаемое значение:

|  | \- Код ошибки в зависимости от типа документа: [графического](errorcodes.md) или [документа-модели](errortype3d.md) при выполнении библиотечной программы. |
| --- | --- |
  
Примечание:

1\. Коды ошибок документа-модели и графического документа частично совпадают, поэтому их нужно обрабатывать в зависимости от выполняемых операций.

2\. Ошибка с номером >0 не является фатальной. Отрицательный номер ошибки приводит к завершению программы.

3\. Текст ошибок можно получить методом [KompasObject::ksStrResult](kompasobject_ksstrresult.md).

4\. Сообщение с текстом ошибки можно получить, используя метод [KompasObject_ksMessageBoxResult](kompasobject_ksmessageboxresult.md).

5\. Сбросить ошибку, если она не фатальная, можно, используя метод [KompasObject_ksResultNULL](kompasobject_ksresultnull.md).

Подразделы:

(отсутствуют)

© ООО «АСКОН-Системы проектирования», 2024. Все права защищены. | Единая телефонная линия: 8-800-700-00-78

  * СодержаниеСодержане
  * Указатель
  * Поиск



|  |  |  |  |  |  |  |
| --- | --- | --- | --- | --- | --- | --- | --- |