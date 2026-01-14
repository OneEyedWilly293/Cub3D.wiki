# PARSING FLOW (cub3d)

```
Legend:
  [BOX] = function/phase
  -->   = next step (success path)
  !!    = error path (prints ft_error + cleanup)
```

`┌───────────────────────────────────────────────────────────┐`
`│ parse_scene(path, game)                                   │`
`│  - init_parser_game(game)                                 │`
`│  - get_line_reset()                                       │`
`│  - fd = open(path)                                        │`
`└───────────────┬───────────────────────────────────────────┘`
                `│`
                `├── fd < 0  !! CANT_OPEN_MAP`
                `│`
                `v`
`┌────────────────────────────────────────────────────────────┐`
`│ METADATA PHASE: parse_identifiers_until_map(fd, game, &fl) │`
`│ Goal: read lines until FIRST map line is found.            │`
`└───────────────┬────────────────────────────────────────────┘`
                `│`
                `│ Loop: line = get_line(fd)`
                `│`
                `v`
        `┌───────────────────────────────┐`
        `│ is_map_line(line) ?           │`
        `└───────────────┬───────────────┘`
                        `│YES`
                        `v`
        `┌───────────────────────────────┐`
        `│ check_meta_complete(game)     │`
        `│  - NO/SO/WE/EA exist          │`
        `│  - Floor + Ceiling exist      │`
        `└───────────────┬───────────────┘`
                        `│OK`
                        `v`
                `fl = line (FIRST MAP LINE)`
                `return SUCCESS (fd is now positioned AFTER that line)`

                        `│ERR`
                        `v`
                `!! free(line)`
                `!! return error to parse_scene()`
                `!! parse_scene(): close(fd) + free_parser_game(game)`

## ------------------- If NOT a map line ------------------------

trim = skip_spaces(line)

  1) Try texture line:
     handle_texture_line(game, trim)
       - matches "NO ", "SO ", "WE ", "EA "
       - validates path exists + ".png"
       - stores ft_strdup(path) into game->tex.*

     returns:
       1  handled OK
       0  not a texture id
      -1  error

  2) If trim starts with 'F' or 'C':
     handle_color_line(game, trim)
       - parse_rgb_line()
       - validates: exactly 2 commas, 3 values, 0..255 range
       - duplicate protection
       - stores into game->floor or game->ceiling

  3) If trim is empty: ignore line

  4) Otherwise: !! WRONG_MSG (invalid components)

Extra "better error" rule:
  If meta is already ready AND a line contains map tiles
  but is NOT a valid map line -> !! INVALID_MAP_CHAR_MSG

If EOF before any map line:
  !! EMPTY_MSG

## =============================================================
## MAP READ + PADDING PHASE: read_map(fd, game, first_line)
## =============================================================

┌───────────────────────────────────────────────────────────┐
│ read_map(fd, game, first_line)                            │
│ Goal: build game->map as a rectangular padded grid.       │
└───────────────┬───────────────────────────────────────────┘
                │
                │ 1) check_map_mode_line(first_line)
                │    - rejects empty-in-map line
                │    - rejects invalid characters
                │
                │ 2) Collect ALL map lines into temp "lines" array
                │    - push_line(&lines, &game->map_h, line)
                │    - track max width: game->map_w
                │
                │ 3) build_grid(game, lines)
                │    - allocate game->map[map_h]
                │    - for each row:
                │        allocate row[map_w]
                │        fill with ' '
                │        copy original line into beginning
                │
                │ 4) free_map(lines)
                v
          return SUCCESS (game->map, map_w, map_h ready)

=============================================================
VALIDATION PHASE: validate_map(game)
=============================================================

┌────────────────────────────────────────────────────────────┐
│ validate_map(game)                                         │
└───────────────┬────────────────────────────────────────────┘
                │
                ├─ if map missing or dimensions invalid:
                │     !! EMPTY_MSG
                │
                v
┌─────────────────────────────────────────────────────────────┐
│ check_player_and_chars(game)                                │
│  - every cell must be one of: '0','1',' ','N','S','E','W'   │
│  - exactly ONE player marker exists                         │
│  - store player_x, player_y, player_dir                     │
└───────────────┬─────────────────────────────────────────────┘
                │ERR -> !! INVALID_MAP_CHAR_MSG / PLAYER_COUNT_MSG
                v
┌─────────────────────────────────────────────────────────────┐
│ validate_map_closed(game)  (Flood fill)                     │
│  - dup_grid() copy of padded map                            │
│  - flood from (player_y, player_x)                          │
│  - if touches border or adjacent ' ' (void) => OPEN map     │
└───────────────┬─────────────────────────────────────────────┘
                │ERR -> !! MAP_OPEN_MSG
                v
          return SUCCESS (scene is valid)

=============================================================
ERROR BEHAVIOR (parse_scene)
=============================================================

Any error anywhere:
  - close(fd)
  - free_parser_game(game)  (frees textures + map)
  - return 1
