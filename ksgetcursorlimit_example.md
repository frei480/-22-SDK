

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


| » Нет разделов более высокого уровня « ksGetCursorLimit - Пример использования | Scroll |
| --- | --- |
  
double x, y; // координаты точки

RequestInfo info; // параметры запроса

memset(&info, 0, sizeof(info)); // очищаем параметры запроса

info.prompt = "Укажите объект"; // строка подсказки

double lim = ::ksGetCursorLimit(); // радиус ловушки курсора

while (::Cursor(&info, &x ,&y, 0)) { // запуск процесса указания точки

reference obj = ::FindObj(x, y, lim); // ближайщий объект

if (::ExistObj(obj)) // если объект найден и существует

::LightObj(obj, 1); // подсвечиваем объект

}

© ООО «АСКОН-Системы проектирования», 2024. Все права защищены. | Единая телефонная линия: 8-800-700-00-78

  * СодержаниеСодержане
  * Указатель
  * Поиск



|  |  |  |  |  |  |  |
| --- | --- | --- | --- | --- | --- | --- | --- |