# Changelog

## 0.6.0

- `DocSession.dispose` writes the draft of the edits the hub has not
  confirmed at once, or clears it when everything was confirmed.
- `DocSession.flushDraft` writes at once the draft the session would write
  in a moment.
- A draft that cannot be read is cleared once told in `rejections`.

## 0.5.0

- `DocSession` reads several frames sent as one message, and asks the hub
  for it.

## 0.2.0

- Text kept by paragraph in trees; `Node.textLength`.

## 0.1.0

- `ot` and `DocSession`, moved out of the loffice package.
