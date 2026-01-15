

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


| » Нет разделов более высокого уровня « ksPointsOnCurveByStep - Пример использования | Scroll |
| --- | --- |
  
double x = 100, y = 100, step = 10.5;

// указанная кривая

reference pObj = ::FindObj(x, y, 1000);

if (::ExistObj(pObj)) { // проверим существование объекта

reference arr = ::ksPointsOnCurveByStep(pObj, step); // массив точек

uint count = ::GetArrayCount(arr); // количество полученных точек

MathPointParam point;

// нарисуем точки

for (uint i = 0; i < count; i++)

if (::GetArrayItem(arr, i, &point, sizeof(MathPointParam)))

::Point(point.x, point.y, 4);

}

© ООО «АСКОН-Системы проектирования», 2024. Все права защищены. | Единая телефонная линия: 8-800-700-00-78

  * СодержаниеСодержане
  * Указатель
  * Поиск



|  |  |  |  |  |  |  |
| --- | --- | --- | --- | --- | --- | --- | --- |