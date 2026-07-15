# Raylib C 知识库笔记

## main
raybuild main.c

## include
```c
#include "raylib.h"

int main(void)
{
    InitWindow(800, 600, "Raylib Demo");
    SetTargetFPS(60);
    while (!WindowShouldClose())
    {
        BeginDrawing();
        ClearBackground(RAYWHITE);
        DrawText("Hello Raylib", 190, 200, 40, LIGHTGRAY);
        EndDrawing();
    }
    CloseWindow();
    return 0;
}
