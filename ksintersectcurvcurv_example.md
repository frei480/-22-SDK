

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


| » Нет разделов более высокого уровня « ksIntersectCurvCurv - пример использования | Scroll |
| --- | --- |
  
reference line = ::LineSeg(-100, -100, 100, 100, 1); // отрезок

reference cir = ::Circle (20, 20, 35, 1); // окружность

reference array = ::CreateArray(POINT_ARR, 0); // создать пустой массив точек пересечения

if (::ksIntersectCurvCurv(line, cir, array) > 0) { // найти точки пересечения кривых

int count = ::GetArrayCount(array); // количество элементов в массиве

char buf[128];

::sprintf(buf, "кол-во элементов = %i", ::GetArrayCount(arr));

::Message(buf);

MathPointParam par;

for (int i = 0; i < count; i) {

if (::GetArrayItem(array, i, &par, sizeof(MathPointParam))) {

::sprintf(buf, "координаты %i-й точки : %g ; %g", i, par.x, par.y);

::Message(buf);

}

}

}

© ООО «АСКОН-Системы проектирования», 2024. Все права защищены. | Единая телефонная линия: 8-800-700-00-78

  * СодержаниеСодержане
  * Указатель
  * Поиск



|  |  |  |  |  |  |  |
| --- | --- | --- | --- | --- | --- | --- | --- |