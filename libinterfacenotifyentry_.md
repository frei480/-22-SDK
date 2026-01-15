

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


| [Создание прикладных библиотек ](libraries_create.md) > [Оформление прикладных библиотек типа ActiveX ](cr119224.md) > [Пример простейшей программы в среде VB, оформленной в виде ActiveX библиотеки КОМПАС ](simple_sample_ax.md) > [Функции ](cr154576.md) LibInterfaceNotifyEntry - Головная функция библиотеки. Подписка на обработку событийот системы | Scroll [ [ [ ](externalgetmenu.md "К следующему разделу")](cr154576.md "На уровень выше")](externalruncommand.md "К предыдущему разделу") |
| --- | --- |
  
Синтаксис:

BOOL LibInterfaceNotifyEntry (IDispatch *application);

Входные параметры:

| application | \- указатель интерфейса приложения [KompasObject](kompasobject.md), |
| --- | --- |
  
Примечание:

Библиотека должна обязательно содержать один из предопределенных методов [ExternalRunCommand](externalruncommand.md), который определяет точку входа в приложение, или LibInterfaceNotifyEntry. Наличие хотя бы одного из этих методов позволяет системе КОМПАС идентифицировать произвольный ActiveX DLL как собственное приложение.

Подразделы:

(отсутствуют)

© ООО «АСКОН-Системы проектирования», 2024. Все права защищены. | Единая телефонная линия: 8-800-700-00-78

  * СодержаниеСодержане
  * Указатель
  * Поиск



|  |  |  |  |  |  |  |
| --- | --- | --- | --- | --- | --- | --- | --- |