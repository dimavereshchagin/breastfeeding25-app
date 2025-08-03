#!/usr/bin/env sh

#
# Copyright 2015 the original author or authors.
#

d=${0%/*}
cd "${d-`pwd`}" || exit

# Путь к Java
JAVA_CMD="java"

# Проверка Java
if ! command -v $JAVA_CMD > /dev/null 2>&1; then
  echo "Ошибка: Java не найдена. Установи Java 8+."
  exit 1
fi

exec "$JAVA_CMD" -jar "gradle/wrapper/gradle-wrapper.jar" "$@"