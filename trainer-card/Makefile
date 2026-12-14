CC     = clang
CFLAGS = -std=c17 -Wall -Wextra -Wpedantic -g
TARGET = trainer_card

.PHONY = build run clean

build: $(TARGET)

$(TARGET): trainer_card.c
	$(CC) $(CFLAGS) trainer_card.c -o $(TARGET)

run: build
	./$(TARGET)

clean:
	rm -rf $(TARGET) $(TARGET).dSYM