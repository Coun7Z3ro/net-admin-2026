---
lang: ru-RU
title: Презентация по лабораторной работе №9
subtitle: Управление SELinux
author:
  - Борисенкова София Павловна
institute:
  - Российский университет дружбы народов, Москва, Россия
date: 05 февраля 2026

toc: false
slide_level: 2
aspectratio: 169
section-titles: true
theme: metropolis
header-includes:
 - \metroset{progressbar=frametitle,sectionpage=progressbar,numbering=fraction}
---

# Цель и задачи работы

## Цель лабораторной работы

Получить навыки работы с контекстом безопасности и политиками SELinux.

## Задачи лабораторной работы

1 Изучить состояние и режимы SELinux  
2 Выполнить переключение режимов Enforcing/Permissive/Disabled  
3 Отработать восстановление контекстов с помощью restorecon и autorelabel  
4 Настроить контекст безопасности для нестандартного DocumentRoot веб-сервера  
5 Изучить работу с переключателями SELinux (booleans)  

# Ход выполнения работы

## Проверка состояния SELinux

![Просмотр состояния SELinux](Screenshot_1.png){ width=75% }

## Отключение SELinux в конфигурации

![Отключение SELinux в /etc/sysconfig/selinux](Screenshot_2.png){ width=75% }

## Проверка после перезагрузки (SELinux Disabled)

![Проверка статуса SELinux после перезагрузки](Screenshot_3.png){ width=75% }

## Возврат в режим Enforcing

![Включение SELinux в режиме enforcing](Screenshot_4.png){ width=75% }

## Восстановление меток при загрузке

![Сообщение о восстановлении меток безопасности](Screenshot_5.png){ width=75% }

## Итоговая проверка состояния

![SELinux включён и работает в enforcing](Screenshot_6.png){ width=75% }

## Контекст безопасности файла /etc/hosts

![Проверка контекста, перенос файла и восстановление restorecon](Screenshot_7.png){ width=75% }

## Автоматическая перемаркировка файловой системы

![Сообщения загрузки при SELinux autorelabel](Screenshot_8.png){ width=75% }

## Настройка httpd.conf (DocumentRoot /web)

![Изменение DocumentRoot и правил доступа](Screenshot_9.png){ width=75% }

## Подготовка каталога /web и запуск httpd

![Создание /web, index.html и запуск службы httpd](Screenshot_10.png){ width=75% }

## Проверка в lynx до настройки SELinux

![Страница по умолчанию до исправления контекстов](Screenshot_11.png){ width=75% }

## Назначение контекста httpd_sys_content_t

![semanage fcontext и restorecon -R для /web](Screenshot_12.png){ width=75% }

## Проверка в lynx после настройки SELinux

![Отображение страницы Welcome to my web-server](Screenshot_13.png){ width=75% }

## ftpd_anon_write: временное и постоянное включение

![Проверка и включение ftpd_anon_write (on / on -P)](Screenshot_14.png){ width=75% }

# Итоги

## Выводы по работе

В ходе работы были изучены режимы SELinux и выполнено их переключение, освоены методы восстановления контекстов безопасности (restorecon и autorelabel), настроен контекст для нестандартного расположения веб-контента и рассмотрены SELinux-переключатели (booleans) с временным и постоянным применением. Полученные навыки применимы при администрировании Linux-систем и устранении проблем доступа, связанных с политиками SELinux.
