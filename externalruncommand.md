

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


| [Создание прикладных библиотек ](libraries_create.md) > [Оформление прикладных библиотек типа ActiveX ](cr119224.md) > [Пример простейшей программы в среде VB, оформленной в виде ActiveX библиотеки КОМПАС ](simple_sample_ax.md) > [Функции ](cr154576.md) ExternalRunCommand - Головная функция библиотеки | Scroll [ [ [ ](libinterfacenotifyentry_.md "К следующему разделу")](cr154576.md "На уровень выше")](getimagewidth.md "К предыдущему разделу") |
| --- | --- |
  
void ExternalRunCommand (short command,

short mode,

IDispatch* kompas);

Синтаксис Visual Basic:

Public Sub ExternalRunCommand (ByVal command As Integer,

ByVal mode As Integer,

ByVal kompas_ As Object)

Входные параметры:

| command | \- номер выполняемой команды; |
| --- | --- |
| mode | \- режим работы: 0 - normal - обычный режим, 1 - demo - вызов из дистрибутивной задачи в деморежиме, 2 - demoEx - вызов из демоверсии; |
| kompas | \- интерфейс [KompasObject](kompasobject.md) или [IApplication.](iapplication.md) |
  
Примечание:

1\. При вызове команды библиотеки из меню, панели инструментов или при редактировании библиотечного элемента по двойному нажатию кнопки мыши управление передается этому методу с номером выбранной команды.

2\. Библиотека должна обязательно содержать один из предопределенных методов ExternalRunCommand, который определяет точку входа в приложение или [LibInterfaceNotifyEntry](libinterfacenotifyentry.md). Наличие хотя бы одного из этих методов позволяет системе КОМПАС идентифицировать произвольный ActiveX DLL как собственное приложение.

3\. Параметр kompas может быть указателем на интерфейс [IApplication](iapplication.md), если в библиотеке есть метод [IsOnApplication7](isonapplication7.md), и этот метод вернул значение TRUE, т.е. библиотека работает на API версии 7. Во всех остальных случаях параметр kompas будет указателем на интерфейс [KompasObject](kompasobject.md).

Подразделы:

(отсутствуют)

© ООО «АСКОН-Системы проектирования», 2024. Все права защищены. | Единая телефонная линия: 8-800-700-00-78

  * СодержаниеСодержане
  * Указатель
  * Поиск



|  |  |  |  |  |  |  |
| --- | --- | --- | --- | --- | --- | --- | --- |