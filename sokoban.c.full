/*
 * sokoban-c — A classic Sokoban puzzle game for the terminal
 *
 * Push all boxes onto goal tiles to clear each level.
 * Use arrow keys to move, 'u' to undo, 'r' to restart,
 * 'n' for next level, 'q' to quit.
 *
 * Compilation: gcc -O2 -Wall -Wextra -o sokoban sokoban.c
 * Usage:       ./sokoban
 *
 * ── Level data ─────────────────────────────────────────────────────
 * Classic Sokoban puzzles (Microban collection).
 */

#include <stdio.h>
#include <stdlib.h>
#include <string.h>
#include <termios.h>
#include <unistd.h>
#include <time.h>

/* ── Board tiles ─────────────────────────────────────────────────── */

typedef enum {
    FLOOR, WALL, GOAL, BOX, BOX_ON_GOAL, PLAYER, PLAYER_ON_GOAL
} Tile;

/* ── Game state ──────────────────────────────────────────────────── */

#define MAX_R 24
#define MAX_C 24
#define MAX_HIST 16384

typedef struct {
    Tile  grid[MAX_R][MAX_C];
    int   rows, cols;
    int   px, py;          /* player position */
    int   goals;           /* total goal tiles */
    int   boxes_ok;        /* boxes sitting on goals */
    int   moves;
} State;

typedef struct { int px, py, bx, by; } Step;
static Step hist[MAX_HIST];
static int  hist_len;

/* ── Sokoban levels (Microban) ───────────────────────────────────── */

static const char *LEVELS[] = {
    /* 1 */ "  #####\n###   #\n# $  #\n#   $ #\n# . . #\n#  .  #\n## @ ##\n #####\n",
    /* 2 */ "########\n#      #\n# .  . #\n# $  $ #\n#  #   #\n##  @ ##\n ######\n",
    /* 3 */ " ####\n##  #\n# $$#\n#. @#\n## ##\n #  #\n #  #\n ####\n",
    /* 4 */ "  #####\n  #   #\n  #$  #\n###  $##\n#  $ $ #\n# #.#  #\n#   .  #\n########\n",
    /* 5 */ "########\n#      #\n# .##. #\n# $  $ #\n#  $   #\n# .##. #\n#   @  #\n########\n",
    /* 6 */ "  ########\n###  #   #\n# $  $ . #\n#   $    #\n##  #  ###\n # $  $ #\n #  . . #\n #   @  #\n ########\n",
    /* 7 */ " ########\n#  .##. #\n# $ ..$ #\n#   ##  #\n## .## ##\n # $  $ #\n #  .  @#\n ########\n",
    /* 8 */ "########\n#  #   #\n# $  . #\n#  $   #\n##  # ##\n # $  #\n #  . #\n #  @ #\n ######\n",
    /* 9 */ " ########\n##      #\n#  .#.  #\n# $ $ $ #\n#  .#.  #\n##  @  #\n ######\n",
    /*10 */ " #######\n##  #  #\n#  # $ #\n# . .$ #\n#  # $ #\n## $ # #\n # . @ #\n #  #  #\n ######\n",
};

#define NUM_LEVELS (int)(sizeof(LEVELS) / sizeof(LEVELS[0]))

/* ── Level loading ───────────────────────────────────────────────── */

static void load_level(State *s, int num)
{
    memset(s, 0, sizeof(*s));
    hist_len = 0;
    s->moves = 0;
    s->goals = 0;
    s->boxes_ok = 0;

    const char *src = LEVELS[num % NUM_LEVELS];
    int r = 0, c = 0;

    for (; *src; src++) {
        if (*src == '\n') { r++; c = 0; continue; }
        if (r >= MAX_R || c >= MAX_C) { c++; continue; }
        switch (*src) {
            case '#': s->grid[r][c] = WALL;        break;
            case ' ': s->grid[r][c] = FLOOR;        break;
            case '.': s->grid[r][c] = GOAL;  s->goals++; break;
            case '$': s->grid[r][c] = BOX;          break;
            case '*': s->grid[r][c] = BOX_ON_GOAL;  s->boxes_ok++; s->goals++; break;
            case '@': s->grid[r][c] = PLAYER;       s->px = r; s->py = c; break;
            case '+': s->grid[r][c] = PLAYER_ON_GOAL; s->px = r; s->py = c; s->goals++; break;
        }
        c++;
        if (c > s->cols) s->cols = c;
    }
    s->rows = r + 1;
}

/* ── Input handling ──────────────────────────────────────────────── */

static struct termios orig_tio;
static int          raw_active;

static void raw_mode(int on)
{
    if (on && !raw_active) {
        struct termios raw;
        tcgetattr(STDIN_FILENO, &orig_tio);
        raw = orig_tio;
        raw.c_lflag &= ~(ECHO | ICANON | ISIG);
        raw.c_cc[VMIN] = 0;
        raw.c_cc[VTIME] = 1;
        tcsetattr(STDIN_FILENO, TCSAFLUSH, &raw);
        raw_active = 1;
    } else if (!on && raw_active) {
        tcsetattr(STDIN_FILENO, TCSAFLUSH, &orig_tio);
        raw_active = 0;
    }
}

/* Read one keypress; returns 0 on timeout/no input */
static int read_key(void)
{
    char c;
    if (read(STDIN_FILENO, &c, 1) != 1) return 0;
    if (c == '\033') {
        char seq[2];
        if (read(STDIN_FILENO, &seq[0], 1) != 1) return 0;
        if (seq[0] != '[') return 0;
        if (read(STDIN_FILENO, &seq[1], 1) != 1) return 0;
        switch (seq[1]) {
            case 'A': return 'W';  /* up */
            case 'B': return 'S';  /* down */
            case 'C': return 'D';  /* right */
            case 'D': return 'A';  /* left */
            default:  return 0;
        }
    }
    return c;
}

/* ── Game logic ──────────────────────────────────────────────────── */

static int level_won(const State *s) { return s->boxes_ok == s->goals; }

static void push_hist(int px, int py, int bx, int by)
{
    if (hist_len < MAX_HIST) {
        hist[hist_len].px = px;
        hist[hist_len].py = py;
        hist[hist_len].bx = bx;
        hist[hist_len].by = by;
        hist_len++;
    }
}

static int try_move(State *s, int dr, int dc)
{
    int nr = s->px + dr;
    int nc = s->py + dc;

    if (nr < 0 || nr >= s->rows || nc < 0 || nc >= s->cols) return 0;
    Tile t = s->grid[nr][nc];

    if (t == WALL) return 0;

    if (t == BOX || t == BOX_ON_GOAL) {
        int br = nr + dr, bc = nc + dc;
        if (br < 0 || br >= s->rows || bc < 0 || bc >= s->cols) return 0;
        Tile bt = s->grid[br][bc];
        if (bt == WALL || bt == BOX || bt == BOX_ON_GOAL) return 0;

        push_hist(s->px, s->py, nr, nc);

        /* move box */
        s->grid[br][bc] = (bt == GOAL) ? BOX_ON_GOAL : BOX;
        if (s->grid[br][bc] == BOX_ON_GOAL) s->boxes_ok++;

        /* clear old box spot */
        s->grid[nr][nc] = (t == BOX_ON_GOAL) ? GOAL : FLOOR;
        if (t == BOX_ON_GOAL) s->boxes_ok--;

        /* move player */
        int was_on_goal = (s->grid[s->px][s->py] == PLAYER_ON_GOAL);
        s->grid[s->px][s->py] = was_on_goal ? GOAL : FLOOR;
        s->px = nr;
        s->py = nc;
        s->grid[nr][nc] = (t == BOX_ON_GOAL) ? PLAYER_ON_GOAL : PLAYER;
        s->moves++;
        return 1;
    }

    if (t == FLOOR || t == GOAL) {
        push_hist(s->px, s->py, -1, -1);
        int was_on_goal = (s->grid[s->px][s->py] == PLAYER_ON_GOAL);
        s->grid[s->px][s->py] = was_on_goal ? GOAL : FLOOR;
        s->px = nr;
        s->py = nc;
        s->grid[nr][nc] = (t == GOAL) ? PLAYER_ON_GOAL : PLAYER;
        s->moves++;
        return 1;
    }

    return 0;
}

static int do_undo(State *s)
{
    if (hist_len == 0) return 0;
    hist_len--;
    Step *h = &hist[hist_len];

    /* restore player */
    int was_on_goal = (s->grid[s->px][s->py] == PLAYER_ON_GOAL);
    s->grid[s->px][s->py] = was_on_goal ? GOAL : FLOOR;
    s->px = h->px;
    s->py = h->py;
    int goal_here = (s->grid[h->px][h->py] == GOAL);
    s->grid[h->px][h->py] = goal_here ? PLAYER_ON_GOAL : PLAYER;

    /* pull box back if one was pushed */
    if (h->bx >= 0) {
        int dr = h->bx - h->px;
        int dc = h->by - h->py;
        int br = h->bx + dr;  /* box's current position */
        int bc = h->by + dc;

        Tile bt = s->grid[br][bc];

        /* restore box's original spot */
        if (s->grid[h->bx][h->by] == GOAL) {
            s->grid[h->bx][h->by] = BOX_ON_GOAL;
            s->boxes_ok++;
        } else {
            s->grid[h->bx][h->by] = BOX;
        }

        /* clear where box currently is */
        if (bt == BOX_ON_GOAL) {
            s->grid[br][bc] = GOAL;
            s->boxes_ok--;
        } else {
            s->grid[br][bc] = FLOOR;
        }
    }

    s->moves--;
    return 1;
}

/* ── Rendering ───────────────────────────────────────────────────── */

static void set_bg(int tile)
{
    switch (tile) {
        case WALL:        write(STDOUT_FILENO, "\033[100m", 5); break;  /* dark grey */
        case GOAL:        write(STDOUT_FILENO, "\033[43m", 5); break;   /* yellow */
        case BOX:         write(STDOUT_FILENO, "\033[44m", 5); break;   /* blue */
        case BOX_ON_GOAL: write(STDOUT_FILENO, "\033[42m", 5); break;   /* green */
        case PLAYER:      write(STDOUT_FILENO, "\033[41m", 5); break;   /* red */
        case PLAYER_ON_GOAL: write(STDOUT_FILENO, "\033[42m", 5); break; /* green */
        default:          write(STDOUT_FILENO, "\033[0m",  4); break;   /* reset */
    }
}

static void draw_cell(Tile t)
{
    set_bg(t);
    switch (t) {
        case WALL:        write(STDOUT_FILENO, "  ", 2); break;
        case FLOOR:       write(STDOUT_FILENO, "  ", 2); break;
        case GOAL:        write(STDOUT_FILENO, "\033[33m..\033[m", 10); break;
        case BOX:         write(STDOUT_FILENO, "\033[1;34m$$", 7);  break;
        case BOX_ON_GOAL: write(STDOUT_FILENO, "\033[1;32m$$", 7);  break;
        case PLAYER:      write(STDOUT_FILENO, "\033[1;31m@@", 7);  break;
        case PLAYER_ON_GOAL: write(STDOUT_FILENO, "\033[1;32;43m@@", 10); break;
    }
    set_bg(-1);
}

static void draw(const State *s, int level_num, const char *msg)
{
    char buf[256];
    int n;

    /* Header */
    if (msg) {
        n = snprintf(buf, sizeof(buf), "\033[32m%s\033[m\n", msg);
        write(STDOUT_FILENO, buf, n);
    } else {
        write(STDOUT_FILENO, "                                 \n", 34);
    }

    /* Progress */
    n = snprintf(buf, sizeof(buf),
        "\033[1mLevel %d/%d\033[m  Moves: %d  Boxes: %d/%d\r\n",
        level_num + 1, NUM_LEVELS, s->moves,
        s->boxes_ok, s->goals);
    write(STDOUT_FILENO, buf, n);

    /* Board */
    for (int r = 0; r < s->rows; r++) {
        for (int c = 0; c < s->cols; c++)
            draw_cell(s->grid[r][c]);
        write(STDOUT_FILENO, "\033[0m\n", 5);
    }

    /* Controls help */
    if (!msg)
        write(STDOUT_FILENO,
            "\033[90mArrows: move  u: undo  r: restart  n: next  q: quit\033[m\n",
            66);
}

/* ── Main ────────────────────────────────────────────────────────── */

int main(void)
{
    State s;
    int cur_level = 0;
    const char *flash = NULL;

    load_level(&s, cur_level);
    write(STDOUT_FILENO, "\033[2J\033[H\033[1m═══ SOKOBAN ═══\033[m\n", 30);
    draw(&s, cur_level, "Push all boxes onto goals!");
    raw_mode(1);

    while (1) {
        int key = read_key();
        if (!key) continue;

        if (key == 'W' || key == 'A' || key == 'S' || key == 'D') {
            int dr = (key == 'S') - (key == 'W');
            int dc = (key == 'D') - (key == 'A');
            if (try_move(&s, dr, dc)) {
                flash = NULL;
                /* re-render board area (skip header) */
                write(STDOUT_FILENO, "\033[4H", 4); /* line 4 = start of board */
                for (int r = 0; r < s.rows; r++) {
                    for (int c = 0; c < s.cols; c++)
                        draw_cell(s.grid[r][c]);
                    write(STDOUT_FILENO, "\033[0m\n", 5);
                }
                /* update status line */
                char stat[128];
                int n = snprintf(stat, sizeof(stat),
                    "\033[3H\033[K\033[1mLevel %d/%d\033[m  Moves: %d  Boxes: %d/%d",
                    cur_level + 1, NUM_LEVELS, s.moves, s.boxes_ok, s.goals);
                write(STDOUT_FILENO, stat, n);

                if (level_won(&s)) {
                    flash = "*** LEVEL COMPLETE! Press 'n' for next level ***";
                    int fl = snprintf(stat, sizeof(stat),
                        "\033[2H\033[K\033[32m%s\033[m", flash);
                    write(STDOUT_FILENO, stat, fl);
                }
            }
        } else if (key == 'u' || key == 'U') {
            if (do_undo(&s)) {
                flash = NULL;
                write(STDOUT_FILENO, "\033[2H\033[K                                 \n", 35);
                write(STDOUT_FILENO, "\033[4H", 4);
                for (int r = 0; r < s.rows; r++) {
                    for (int c = 0; c < s.cols; c++)
                        draw_cell(s.grid[r][c]);
                    write(STDOUT_FILENO, "\033[0m\n", 5);
                }
                char stat[128];
                int n = snprintf(stat, sizeof(stat),
                    "\033[3H\033[K\033[1mLevel %d/%d\033[m  Moves: %d  Boxes: %d/%d",
                    cur_level + 1, NUM_LEVELS, s.moves, s.boxes_ok, s.goals);
                write(STDOUT_FILENO, stat, n);
            }
        } else if (key == 'r' || key == 'R') {
            load_level(&s, cur_level);
            flash = NULL;
            write(STDOUT_FILENO, "\033[2J\033[H\033[1m═══ SOKOBAN ═══\033[m\n", 30);
            draw(&s, cur_level, "Level restarted!");
        } else if (key == 'n' || key == 'N') {
            if (cur_level + 1 < NUM_LEVELS) {
                cur_level++;
                load_level(&s, cur_level);
                flash = NULL;
                write(STDOUT_FILENO, "\033[2J\033[H\033[1m═══ SOKOBAN ═══\033[m\n", 30);
                draw(&s, cur_level, NULL);
            }
        } else if (key == 'q' || key == 'Q') {
            break;
        }
    }

    raw_mode(0);
    write(STDOUT_FILENO, "\033[2J\033[HThanks for playing!\n", 26);
    return 0;
}
