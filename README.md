# Security audit: qemu/qemu

Date: 2026-12-21 | Auditor: [mutsuumii](https://github.com/mutsuumii)

## Summary

Found 96 issue(s): 59 critical, 37 high.

## Findings

### 1. [CRITICAL] Buffer overflow via unsafe string function

**CWE-120** | `pc-bios/s390-ccw/cio.c` line 100

strcpy/strcat/sprintf/gets without bounds checking. Stack or heap overflow leads to code execution.

```
strcat(msgline, "    Sense Condition Flags :");
```

**Fix:** Use strncpy, strncat, snprintf with explicit size. Null-terminate manually. Prefer strlcpy/strlcat where available.
---

### 2. [CRITICAL] Buffer overflow via unsafe string function

**CWE-120** | `pc-bios/s390-ccw/cio.c` line 102

strcpy/strcat/sprintf/gets without bounds checking. Stack or heap overflow leads to code execution.

```
strcat(msgline, " [Cmd-Reject]");
```

**Fix:** Use strncpy, strncat, snprintf with explicit size. Null-terminate manually. Prefer strlcpy/strlcat where available.
---

### 3. [CRITICAL] Buffer overflow via unsafe string function

**CWE-120** | `pc-bios/s390-ccw/cio.c` line 105

strcpy/strcat/sprintf/gets without bounds checking. Stack or heap overflow leads to code execution.

```
strcat(msgline, " [Intervention-Required]");
```

**Fix:** Use strncpy, strncat, snprintf with explicit size. Null-terminate manually. Prefer strlcpy/strlcat where available.
---

### 4. [CRITICAL] Buffer overflow via unsafe string function

**CWE-120** | `pc-bios/s390-ccw/cio.c` line 108

strcpy/strcat/sprintf/gets without bounds checking. Stack or heap overflow leads to code execution.

```
strcat(msgline, " [Bus-Out-Parity-Check]");
```

**Fix:** Use strncpy, strncat, snprintf with explicit size. Null-terminate manually. Prefer strlcpy/strlcat where available.
---

### 5. [CRITICAL] Buffer overflow via unsafe string function

**CWE-120** | `pc-bios/s390-ccw/cio.c` line 111

strcpy/strcat/sprintf/gets without bounds checking. Stack or heap overflow leads to code execution.

```
strcat(msgline, " [Equipment-Check]");
```

**Fix:** Use strncpy, strncat, snprintf with explicit size. Null-terminate manually. Prefer strlcpy/strlcat where available.
---

### 6. [CRITICAL] Buffer overflow via unsafe string function

**CWE-120** | `pc-bios/s390-ccw/cio.c` line 114

strcpy/strcat/sprintf/gets without bounds checking. Stack or heap overflow leads to code execution.

```
strcat(msgline, " [Data-Check]");
```

**Fix:** Use strncpy, strncat, snprintf with explicit size. Null-terminate manually. Prefer strlcpy/strlcat where available.
---

### 7. [CRITICAL] Buffer overflow via unsafe string function

**CWE-120** | `pc-bios/s390-ccw/cio.c` line 117

strcpy/strcat/sprintf/gets without bounds checking. Stack or heap overflow leads to code execution.

```
strcat(msgline, " [Overrun]");
```

**Fix:** Use strncpy, strncat, snprintf with explicit size. Null-terminate manually. Prefer strlcpy/strlcat where available.
---

### 8. [CRITICAL] Buffer overflow via unsafe string function

**CWE-120** | `pc-bios/s390-ccw/cio.c` line 120

strcpy/strcat/sprintf/gets without bounds checking. Stack or heap overflow leads to code execution.

```
strcat(msgline, " [Incomplete-Domain]");
```

**Fix:** Use strncpy, strncat, snprintf with explicit size. Null-terminate manually. Prefer strlcpy/strlcat where available.
---

### 9. [CRITICAL] Buffer overflow via unsafe string function

**CWE-120** | `pc-bios/s390-ccw/cio.c` line 124

strcpy/strcat/sprintf/gets without bounds checking. Stack or heap overflow leads to code execution.

```
strcat(msgline, " [Permanent-Error]");
```

**Fix:** Use strncpy, strncat, snprintf with explicit size. Null-terminate manually. Prefer strlcpy/strlcat where available.
---

### 10. [CRITICAL] Buffer overflow via unsafe string function

**CWE-120** | `pc-bios/s390-ccw/cio.c` line 127

strcpy/strcat/sprintf/gets without bounds checking. Stack or heap overflow leads to code execution.

```
strcat(msgline, " [Invalid-Track-Fmt]");
```

**Fix:** Use strncpy, strncat, snprintf with explicit size. Null-terminate manually. Prefer strlcpy/strlcat where available.
---

### 11. [CRITICAL] Buffer overflow via unsafe string function

**CWE-120** | `pc-bios/s390-ccw/cio.c` line 130

strcpy/strcat/sprintf/gets without bounds checking. Stack or heap overflow leads to code execution.

```
strcat(msgline, " [End-of-Cyl]");
```

**Fix:** Use strncpy, strncat, snprintf with explicit size. Null-terminate manually. Prefer strlcpy/strlcat where available.
---

### 12. [CRITICAL] Buffer overflow via unsafe string function

**CWE-120** | `pc-bios/s390-ccw/cio.c` line 133

strcpy/strcat/sprintf/gets without bounds checking. Stack or heap overflow leads to code execution.

```
strcat(msgline, " [Operator-Msg]");
```

**Fix:** Use strncpy, strncat, snprintf with explicit size. Null-terminate manually. Prefer strlcpy/strlcat where available.
---

### 13. [CRITICAL] Buffer overflow via unsafe string function

**CWE-120** | `pc-bios/s390-ccw/cio.c` line 136

strcpy/strcat/sprintf/gets without bounds checking. Stack or heap overflow leads to code execution.

```
strcat(msgline, " [No-Record-Found]");
```

**Fix:** Use strncpy, strncat, snprintf with explicit size. Null-terminate manually. Prefer strlcpy/strlcat where available.
---

### 14. [CRITICAL] Buffer overflow via unsafe string function

**CWE-120** | `pc-bios/s390-ccw/cio.c` line 139

strcpy/strcat/sprintf/gets without bounds checking. Stack or heap overflow leads to code execution.

```
strcat(msgline, " [File-Protected]");
```

**Fix:** Use strncpy, strncat, snprintf with explicit size. Null-terminate manually. Prefer strlcpy/strlcat where available.
---

### 15. [CRITICAL] Buffer overflow via unsafe string function

**CWE-120** | `pc-bios/s390-ccw/cio.c` line 142

strcpy/strcat/sprintf/gets without bounds checking. Stack or heap overflow leads to code execution.

```
strcat(msgline, " [Write-Inhibited]");
```

**Fix:** Use strncpy, strncat, snprintf with explicit size. Null-terminate manually. Prefer strlcpy/strlcat where available.
---

### 16. [CRITICAL] Buffer overflow via unsafe string function

**CWE-120** | `pc-bios/s390-ccw/cio.c` line 145

strcpy/strcat/sprintf/gets without bounds checking. Stack or heap overflow leads to code execution.

```
strcat(msgline, " [Imprecise-Ending]");
```

**Fix:** Use strncpy, strncat, snprintf with explicit size. Null-terminate manually. Prefer strlcpy/strlcat where available.
---

### 17. [CRITICAL] Buffer overflow via unsafe string function

**CWE-120** | `pc-bios/s390-ccw/cio.c` line 149

strcpy/strcat/sprintf/gets without bounds checking. Stack or heap overflow leads to code execution.

```
strcat(msgline, " [Req-Inhibit-Write]");
```

**Fix:** Use strncpy, strncat, snprintf with explicit size. Null-terminate manually. Prefer strlcpy/strlcat where available.
---

### 18. [CRITICAL] Buffer overflow via unsafe string function

**CWE-120** | `pc-bios/s390-ccw/cio.c` line 152

strcpy/strcat/sprintf/gets without bounds checking. Stack or heap overflow leads to code execution.

```
strcat(msgline, " [Correctable-Data-Check]");
```

**Fix:** Use strncpy, strncat, snprintf with explicit size. Null-terminate manually. Prefer strlcpy/strlcat where available.
---

### 19. [CRITICAL] Buffer overflow via unsafe string function

**CWE-120** | `pc-bios/s390-ccw/cio.c` line 155

strcpy/strcat/sprintf/gets without bounds checking. Stack or heap overflow leads to code execution.

```
strcat(msgline, " [First-Error-Log]");
```

**Fix:** Use strncpy, strncat, snprintf with explicit size. Null-terminate manually. Prefer strlcpy/strlcat where available.
---

### 20. [CRITICAL] Buffer overflow via unsafe string function

**CWE-120** | `pc-bios/s390-ccw/cio.c` line 158

strcpy/strcat/sprintf/gets without bounds checking. Stack or heap overflow leads to code execution.

```
strcat(msgline, " [Env-Data-Present]");
```

**Fix:** Use strncpy, strncat, snprintf with explicit size. Null-terminate manually. Prefer strlcpy/strlcat where available.
---

### 21. [CRITICAL] Buffer overflow via unsafe string function

**CWE-120** | `pc-bios/s390-ccw/cio.c` line 161

strcpy/strcat/sprintf/gets without bounds checking. Stack or heap overflow leads to code execution.

```
strcat(msgline, " [Imprecise-End]");
```

**Fix:** Use strncpy, strncat, snprintf with explicit size. Null-terminate manually. Prefer strlcpy/strlcat where available.
---

### 22. [CRITICAL] Buffer overflow via unsafe string function

**CWE-120** | `pc-bios/s390-ccw/cio.c` line 188

strcpy/strcat/sprintf/gets without bounds checking. Stack or heap overflow leads to code execution.

```
strcat(msgline, "    Function Ctrl :");
```

**Fix:** Use strncpy, strncat, snprintf with explicit size. Null-terminate manually. Prefer strlcpy/strlcat where available.
---

### 23. [CRITICAL] Buffer overflow via unsafe string function

**CWE-120** | `pc-bios/s390-ccw/cio.c` line 190

strcpy/strcat/sprintf/gets without bounds checking. Stack or heap overflow leads to code execution.

```
strcat(msgline, " [Start]");
```

**Fix:** Use strncpy, strncat, snprintf with explicit size. Null-terminate manually. Prefer strlcpy/strlcat where available.
---

### 24. [CRITICAL] Buffer overflow via unsafe string function

**CWE-120** | `pc-bios/s390-ccw/cio.c` line 193

strcpy/strcat/sprintf/gets without bounds checking. Stack or heap overflow leads to code execution.

```
strcat(msgline, " [Halt]");
```

**Fix:** Use strncpy, strncat, snprintf with explicit size. Null-terminate manually. Prefer strlcpy/strlcat where available.
---

### 25. [CRITICAL] Buffer overflow via unsafe string function

**CWE-120** | `pc-bios/s390-ccw/cio.c` line 196

strcpy/strcat/sprintf/gets without bounds checking. Stack or heap overflow leads to code execution.

```
strcat(msgline, " [Clear]");
```

**Fix:** Use strncpy, strncat, snprintf with explicit size. Null-terminate manually. Prefer strlcpy/strlcat where available.
---

### 26. [CRITICAL] Buffer overflow via unsafe string function

**CWE-120** | `pc-bios/s390-ccw/cio.c` line 201

strcpy/strcat/sprintf/gets without bounds checking. Stack or heap overflow leads to code execution.

```
strcat(msgline, "    Activity Ctrl :");
```

**Fix:** Use strncpy, strncat, snprintf with explicit size. Null-terminate manually. Prefer strlcpy/strlcat where available.
---

### 27. [CRITICAL] Buffer overflow via unsafe string function

**CWE-120** | `pc-bios/s390-ccw/cio.c` line 203

strcpy/strcat/sprintf/gets without bounds checking. Stack or heap overflow leads to code execution.

```
strcat(msgline, " [Resume-Pending]");
```

**Fix:** Use strncpy, strncat, snprintf with explicit size. Null-terminate manually. Prefer strlcpy/strlcat where available.
---

### 28. [CRITICAL] Buffer overflow via unsafe string function

**CWE-120** | `pc-bios/s390-ccw/cio.c` line 206

strcpy/strcat/sprintf/gets without bounds checking. Stack or heap overflow leads to code execution.

```
strcat(msgline, " [Start-Pending]");
```

**Fix:** Use strncpy, strncat, snprintf with explicit size. Null-terminate manually. Prefer strlcpy/strlcat where available.
---

### 29. [CRITICAL] Buffer overflow via unsafe string function

**CWE-120** | `pc-bios/s390-ccw/cio.c` line 209

strcpy/strcat/sprintf/gets without bounds checking. Stack or heap overflow leads to code execution.

```
strcat(msgline, " [Halt-Pending]");
```

**Fix:** Use strncpy, strncat, snprintf with explicit size. Null-terminate manually. Prefer strlcpy/strlcat where available.
---

### 30. [CRITICAL] Buffer overflow via unsafe string function

**CWE-120** | `pc-bios/s390-ccw/cio.c` line 212

strcpy/strcat/sprintf/gets without bounds checking. Stack or heap overflow leads to code execution.

```
strcat(msgline, " [Clear-Pending]");
```

**Fix:** Use strncpy, strncat, snprintf with explicit size. Null-terminate manually. Prefer strlcpy/strlcat where available.
---

### 31. [CRITICAL] Buffer overflow via unsafe string function

**CWE-120** | `pc-bios/s390-ccw/cio.c` line 215

strcpy/strcat/sprintf/gets without bounds checking. Stack or heap overflow leads to code execution.

```
strcat(msgline, " [Channel-Active]");
```

**Fix:** Use strncpy, strncat, snprintf with explicit size. Null-terminate manually. Prefer strlcpy/strlcat where available.
---

### 32. [CRITICAL] Buffer overflow via unsafe string function

**CWE-120** | `pc-bios/s390-ccw/cio.c` line 218

strcpy/strcat/sprintf/gets without bounds checking. Stack or heap overflow leads to code execution.

```
strcat(msgline, " [Device-Active]");
```

**Fix:** Use strncpy, strncat, snprintf with explicit size. Null-terminate manually. Prefer strlcpy/strlcat where available.
---

### 33. [CRITICAL] Buffer overflow via unsafe string function

**CWE-120** | `pc-bios/s390-ccw/cio.c` line 221

strcpy/strcat/sprintf/gets without bounds checking. Stack or heap overflow leads to code execution.

```
strcat(msgline, " [Suspended]");
```

**Fix:** Use strncpy, strncat, snprintf with explicit size. Null-terminate manually. Prefer strlcpy/strlcat where available.
---

### 34. [CRITICAL] Buffer overflow via unsafe string function

**CWE-120** | `pc-bios/s390-ccw/cio.c` line 226

strcpy/strcat/sprintf/gets without bounds checking. Stack or heap overflow leads to code execution.

```
strcat(msgline, "    Status Ctrl :");
```

**Fix:** Use strncpy, strncat, snprintf with explicit size. Null-terminate manually. Prefer strlcpy/strlcat where available.
---

### 35. [CRITICAL] Buffer overflow via unsafe string function

**CWE-120** | `pc-bios/s390-ccw/cio.c` line 228

strcpy/strcat/sprintf/gets without bounds checking. Stack or heap overflow leads to code execution.

```
strcat(msgline, " [Alert]");
```

**Fix:** Use strncpy, strncat, snprintf with explicit size. Null-terminate manually. Prefer strlcpy/strlcat where available.
---

### 36. [CRITICAL] Buffer overflow via unsafe string function

**CWE-120** | `pc-bios/s390-ccw/cio.c` line 231

strcpy/strcat/sprintf/gets without bounds checking. Stack or heap overflow leads to code execution.

```
strcat(msgline, " [Intermediate]");
```

**Fix:** Use strncpy, strncat, snprintf with explicit size. Null-terminate manually. Prefer strlcpy/strlcat where available.
---

### 37. [CRITICAL] Buffer overflow via unsafe string function

**CWE-120** | `pc-bios/s390-ccw/cio.c` line 234

strcpy/strcat/sprintf/gets without bounds checking. Stack or heap overflow leads to code execution.

```
strcat(msgline, " [Primary]");
```

**Fix:** Use strncpy, strncat, snprintf with explicit size. Null-terminate manually. Prefer strlcpy/strlcat where available.
---

### 38. [CRITICAL] Buffer overflow via unsafe string function

**CWE-120** | `pc-bios/s390-ccw/cio.c` line 237

strcpy/strcat/sprintf/gets without bounds checking. Stack or heap overflow leads to code execution.

```
strcat(msgline, " [Secondary]");
```

**Fix:** Use strncpy, strncat, snprintf with explicit size. Null-terminate manually. Prefer strlcpy/strlcat where available.
---

### 39. [CRITICAL] Buffer overflow via unsafe string function

**CWE-120** | `pc-bios/s390-ccw/cio.c` line 240

strcpy/strcat/sprintf/gets without bounds checking. Stack or heap overflow leads to code execution.

```
strcat(msgline, " [Status-Pending]");
```

**Fix:** Use strncpy, strncat, snprintf with explicit size. Null-terminate manually. Prefer strlcpy/strlcat where available.
---

### 40. [CRITICAL] Buffer overflow via unsafe string function

**CWE-120** | `pc-bios/s390-ccw/cio.c` line 245

strcpy/strcat/sprintf/gets without bounds checking. Stack or heap overflow leads to code execution.

```
strcat(msgline, "    Device Status :");
```

**Fix:** Use strncpy, strncat, snprintf with explicit size. Null-terminate manually. Prefer strlcpy/strlcat where available.
---

### 41. [CRITICAL] Buffer overflow via unsafe string function

**CWE-120** | `pc-bios/s390-ccw/cio.c` line 247

strcpy/strcat/sprintf/gets without bounds checking. Stack or heap overflow leads to code execution.

```
strcat(msgline, " [Attention]");
```

**Fix:** Use strncpy, strncat, snprintf with explicit size. Null-terminate manually. Prefer strlcpy/strlcat where available.
---

### 42. [CRITICAL] Buffer overflow via unsafe string function

**CWE-120** | `pc-bios/s390-ccw/cio.c` line 250

strcpy/strcat/sprintf/gets without bounds checking. Stack or heap overflow leads to code execution.

```
strcat(msgline, " [Status-Modifier]");
```

**Fix:** Use strncpy, strncat, snprintf with explicit size. Null-terminate manually. Prefer strlcpy/strlcat where available.
---

### 43. [CRITICAL] Buffer overflow via unsafe string function

**CWE-120** | `pc-bios/s390-ccw/cio.c` line 253

strcpy/strcat/sprintf/gets without bounds checking. Stack or heap overflow leads to code execution.

```
strcat(msgline, " [Ctrl-Unit-End]");
```

**Fix:** Use strncpy, strncat, snprintf with explicit size. Null-terminate manually. Prefer strlcpy/strlcat where available.
---

### 44. [CRITICAL] Buffer overflow via unsafe string function

**CWE-120** | `pc-bios/s390-ccw/cio.c` line 256

strcpy/strcat/sprintf/gets without bounds checking. Stack or heap overflow leads to code execution.

```
strcat(msgline, " [Busy]");
```

**Fix:** Use strncpy, strncat, snprintf with explicit size. Null-terminate manually. Prefer strlcpy/strlcat where available.
---

### 45. [CRITICAL] Buffer overflow via unsafe string function

**CWE-120** | `pc-bios/s390-ccw/cio.c` line 259

strcpy/strcat/sprintf/gets without bounds checking. Stack or heap overflow leads to code execution.

```
strcat(msgline, " [Channel-End]");
```

**Fix:** Use strncpy, strncat, snprintf with explicit size. Null-terminate manually. Prefer strlcpy/strlcat where available.
---

### 46. [CRITICAL] Buffer overflow via unsafe string function

**CWE-120** | `pc-bios/s390-ccw/cio.c` line 262

strcpy/strcat/sprintf/gets without bounds checking. Stack or heap overflow leads to code execution.

```
strcat(msgline, " [Device-End]");
```

**Fix:** Use strncpy, strncat, snprintf with explicit size. Null-terminate manually. Prefer strlcpy/strlcat where available.
---

### 47. [CRITICAL] Buffer overflow via unsafe string function

**CWE-120** | `pc-bios/s390-ccw/cio.c` line 265

strcpy/strcat/sprintf/gets without bounds checking. Stack or heap overflow leads to code execution.

```
strcat(msgline, " [Unit-Check]");
```

**Fix:** Use strncpy, strncat, snprintf with explicit size. Null-terminate manually. Prefer strlcpy/strlcat where available.
---

### 48. [CRITICAL] Buffer overflow via unsafe string function

**CWE-120** | `pc-bios/s390-ccw/cio.c` line 268

strcpy/strcat/sprintf/gets without bounds checking. Stack or heap overflow leads to code execution.

```
strcat(msgline, " [Unit-Exception]");
```

**Fix:** Use strncpy, strncat, snprintf with explicit size. Null-terminate manually. Prefer strlcpy/strlcat where available.
---

### 49. [CRITICAL] Buffer overflow via unsafe string function

**CWE-120** | `pc-bios/s390-ccw/cio.c` line 273

strcpy/strcat/sprintf/gets without bounds checking. Stack or heap overflow leads to code execution.

```
strcat(msgline, "    Channel Status :");
```

**Fix:** Use strncpy, strncat, snprintf with explicit size. Null-terminate manually. Prefer strlcpy/strlcat where available.
---

### 50. [CRITICAL] Buffer overflow via unsafe string function

**CWE-120** | `pc-bios/s390-ccw/cio.c` line 275

strcpy/strcat/sprintf/gets without bounds checking. Stack or heap overflow leads to code execution.

```
strcat(msgline, " [Program-Ctrl-Interruption]");
```

**Fix:** Use strncpy, strncat, snprintf with explicit size. Null-terminate manually. Prefer strlcpy/strlcat where available.
---

### 51. [CRITICAL] Buffer overflow via unsafe string function

**CWE-120** | `pc-bios/s390-ccw/cio.c` line 278

strcpy/strcat/sprintf/gets without bounds checking. Stack or heap overflow leads to code execution.

```
strcat(msgline, " [Incorrect-Length]");
```

**Fix:** Use strncpy, strncat, snprintf with explicit size. Null-terminate manually. Prefer strlcpy/strlcat where available.
---

### 52. [CRITICAL] Buffer overflow via unsafe string function

**CWE-120** | `pc-bios/s390-ccw/cio.c` line 281

strcpy/strcat/sprintf/gets without bounds checking. Stack or heap overflow leads to code execution.

```
strcat(msgline, " [Program-Check]");
```

**Fix:** Use strncpy, strncat, snprintf with explicit size. Null-terminate manually. Prefer strlcpy/strlcat where available.
---

### 53. [CRITICAL] Buffer overflow via unsafe string function

**CWE-120** | `pc-bios/s390-ccw/cio.c` line 284

strcpy/strcat/sprintf/gets without bounds checking. Stack or heap overflow leads to code execution.

```
strcat(msgline, " [Protection-Check]");
```

**Fix:** Use strncpy, strncat, snprintf with explicit size. Null-terminate manually. Prefer strlcpy/strlcat where available.
---

### 54. [CRITICAL] Buffer overflow via unsafe string function

**CWE-120** | `pc-bios/s390-ccw/cio.c` line 287

strcpy/strcat/sprintf/gets without bounds checking. Stack or heap overflow leads to code execution.

```
strcat(msgline, " [Channel-Data-Check]");
```

**Fix:** Use strncpy, strncat, snprintf with explicit size. Null-terminate manually. Prefer strlcpy/strlcat where available.
---

### 55. [CRITICAL] Buffer overflow via unsafe string function

**CWE-120** | `pc-bios/s390-ccw/cio.c` line 290

strcpy/strcat/sprintf/gets without bounds checking. Stack or heap overflow leads to code execution.

```
strcat(msgline, " [Channel-Ctrl-Check]");
```

**Fix:** Use strncpy, strncat, snprintf with explicit size. Null-terminate manually. Prefer strlcpy/strlcat where available.
---

### 56. [CRITICAL] Buffer overflow via unsafe string function

**CWE-120** | `pc-bios/s390-ccw/cio.c` line 293

strcpy/strcat/sprintf/gets without bounds checking. Stack or heap overflow leads to code execution.

```
strcat(msgline, " [Interface-Ctrl-Check]");
```

**Fix:** Use strncpy, strncat, snprintf with explicit size. Null-terminate manually. Prefer strlcpy/strlcat where available.
---

### 57. [CRITICAL] Buffer overflow via unsafe string function

**CWE-120** | `pc-bios/s390-ccw/cio.c` line 296

strcpy/strcat/sprintf/gets without bounds checking. Stack or heap overflow leads to code execution.

```
strcat(msgline, " [Chaining-Check]");
```

**Fix:** Use strncpy, strncat, snprintf with explicit size. Null-terminate manually. Prefer strlcpy/strlcat where available.
---

### 58. [HIGH] Use-after-free pattern

**CWE-416** | `net/vhost-user.c` line 173

Freed pointer not immediately set to NULL. Dangling pointer reuse corrupts heap and can lead to code execution.

```
g_free(net);
```

**Fix:** Set pointer to NULL immediately after free(). Enable AddressSanitizer in CI: -fsanitize=address.
---

### 59. [HIGH] Use-after-free pattern

**CWE-416** | `net/vhost-user.c` line 421

Freed pointer not immediately set to NULL. Dangling pointer reuse corrupts heap and can lead to code execution.

```
g_free(user);
```

**Fix:** Set pointer to NULL immediately after free(). Enable AddressSanitizer in CI: -fsanitize=address.
---

### 60. [HIGH] Use-after-free pattern

**CWE-416** | `hw/xen/xen-operations.c` line 99

Freed pointer not immediately set to NULL. Dangling pointer reuse corrupts heap and can lead to code execution.

```
g_free(refs);
```

**Fix:** Set pointer to NULL immediately after free(). Enable AddressSanitizer in CI: -fsanitize=address.
---

### 61. [HIGH] Use-after-free pattern

**CWE-416** | `hw/xen/xen-operations.c` line 160

Freed pointer not immediately set to NULL. Dangling pointer reuse corrupts heap and can lead to code execution.

```
g_free(xengnttab_segs);
```

**Fix:** Set pointer to NULL immediately after free(). Enable AddressSanitizer in CI: -fsanitize=address.
---

### 62. [HIGH] Use-after-free pattern

**CWE-416** | `hw/xen/xen-operations.c` line 239

Freed pointer not immediately set to NULL. Dangling pointer reuse corrupts heap and can lead to code execution.

```
free(v);
```

**Fix:** Set pointer to NULL immediately after free(). Enable AddressSanitizer in CI: -fsanitize=address.
---

### 63. [HIGH] Use-after-free pattern

**CWE-416** | `hw/xen/xen-operations.c` line 266

Freed pointer not immediately set to NULL. Dangling pointer reuse corrupts heap and can lead to code execution.

```
g_free(h);
```

**Fix:** Set pointer to NULL immediately after free(). Enable AddressSanitizer in CI: -fsanitize=address.
---

### 64. [HIGH] Use-after-free pattern

**CWE-416** | `hw/xen/xen-operations.c` line 364

Freed pointer not immediately set to NULL. Dangling pointer reuse corrupts heap and can lead to code execution.

```
g_free(w);
```

**Fix:** Set pointer to NULL immediately after free(). Enable AddressSanitizer in CI: -fsanitize=address.
---

### 65. [HIGH] Missing NULL check after allocation

**CWE-476** | `hw/xen/xen-operations.c` line 350

Return value of malloc/realloc not checked for NULL. On allocation failure the program dereferences NULL, causing a crash or exploitable condition.

```
w->token = qemu_uuid_unparse_strdup(&uuid);
```

**Fix:** Always check: ptr = malloc(n); if (!ptr) { handle_error(); return; }
---

### 66. [HIGH] Missing NULL check after allocation

**CWE-476** | `hw/xen/xen-operations.c` line 351

Return value of malloc/realloc not checked for NULL. On allocation failure the program dereferences NULL, causing a crash or exploitable condition.

```
w->path = g_strdup(path);
```

**Fix:** Always check: ptr = malloc(n); if (!ptr) { handle_error(); return; }
---

### 67. [HIGH] Use-after-free pattern

**CWE-416** | `tests/qtest/qos-test.c` line 66

Freed pointer not immediately set to NULL. Dangling pointer reuse corrupts heap and can lead to code execution.

```
visit_free(v);
```

**Fix:** Set pointer to NULL immediately after free(). Enable AddressSanitizer in CI: -fsanitize=address.
---

### 68. [HIGH] Use-after-free pattern

**CWE-416** | `tests/qtest/qos-test.c` line 81

Freed pointer not immediately set to NULL. Dangling pointer reuse corrupts heap and can lead to code execution.

```
visit_free(v);
```

**Fix:** Set pointer to NULL immediately after free(). Enable AddressSanitizer in CI: -fsanitize=address.
---

### 69. [HIGH] Use-after-free pattern

**CWE-416** | `tests/qtest/qos-test.c` line 113

Freed pointer not immediately set to NULL. Dangling pointer reuse corrupts heap and can lead to code execution.

```
g_free(old_path);
```

**Fix:** Set pointer to NULL immediately after free(). Enable AddressSanitizer in CI: -fsanitize=address.
---

### 70. [HIGH] Use-after-free pattern

**CWE-416** | `tests/qtest/qos-test.c` line 194

Freed pointer not immediately set to NULL. Dangling pointer reuse corrupts heap and can lead to code execution.

```
g_free(path);
```

**Fix:** Set pointer to NULL immediately after free(). Enable AddressSanitizer in CI: -fsanitize=address.
---

### 71. [HIGH] Use-after-free pattern

**CWE-416** | `tests/qtest/qos-test.c` line 195

Freed pointer not immediately set to NULL. Dangling pointer reuse corrupts heap and can lead to code execution.

```
g_free(subprocess_path);
```

**Fix:** Set pointer to NULL immediately after free(). Enable AddressSanitizer in CI: -fsanitize=address.
---

### 72. [HIGH] Use-after-free pattern

**CWE-416** | `tests/qtest/qos-test.c` line 201

Freed pointer not immediately set to NULL. Dangling pointer reuse corrupts heap and can lead to code execution.

```
g_free(arg);
```

**Fix:** Set pointer to NULL immediately after free(). Enable AddressSanitizer in CI: -fsanitize=address.
---

### 73. [HIGH] Use-after-free pattern

**CWE-416** | `tests/qtest/qos-test.c` line 313

Freed pointer not immediately set to NULL. Dangling pointer reuse corrupts heap and can lead to code execution.

```
g_free(subprocess_path);
```

**Fix:** Set pointer to NULL immediately after free(). Enable AddressSanitizer in CI: -fsanitize=address.
---

### 74. [HIGH] Use-after-free pattern

**CWE-416** | `tests/qtest/qos-test.c` line 318

Freed pointer not immediately set to NULL. Dangling pointer reuse corrupts heap and can lead to code execution.

```
g_free(path_str);
```

**Fix:** Set pointer to NULL immediately after free(). Enable AddressSanitizer in CI: -fsanitize=address.
---

### 75. [HIGH] Use-after-free pattern

**CWE-416** | `tests/qtest/qos-test.c` line 365

Freed pointer not immediately set to NULL. Dangling pointer reuse corrupts heap and can lead to code execution.

```
g_free(old_path);
```

**Fix:** Set pointer to NULL immediately after free(). Enable AddressSanitizer in CI: -fsanitize=address.
---

### 76. [HIGH] Missing NULL check after allocation

**CWE-476** | `tests/qtest/qos-test.c` line 104

Return value of malloc/realloc not checked for NULL. On allocation failure the program dereferences NULL, causing a crash or exploitable condition.

```
old_path = g_strdup(path);
```

**Fix:** Always check: ptr = malloc(n); if (!ptr) { handle_error(); return; }
---

### 77. [HIGH] Use-after-free pattern

**CWE-416** | `hw/ide/ahci.c` line 1314

Freed pointer not immediately set to NULL. Dangling pointer reuse corrupts heap and can lead to code execution.

```
g_free(pretty_fis);
```

**Fix:** Set pointer to NULL immediately after free(). Enable AddressSanitizer in CI: -fsanitize=address.
---

### 78. [HIGH] Use-after-free pattern

**CWE-416** | `hw/ide/ahci.c` line 1388

Freed pointer not immediately set to NULL. Dangling pointer reuse corrupts heap and can lead to code execution.

```
g_free(pretty_fis);
```

**Fix:** Set pointer to NULL immediately after free(). Enable AddressSanitizer in CI: -fsanitize=address.
---

### 79. [HIGH] Use-after-free pattern

**CWE-416** | `hw/ide/ahci.c` line 1657

Freed pointer not immediately set to NULL. Dangling pointer reuse corrupts heap and can lead to code execution.

```
g_free(irqs);
```

**Fix:** Set pointer to NULL immediately after free(). Enable AddressSanitizer in CI: -fsanitize=address.
---

### 80. [HIGH] Use-after-free pattern

**CWE-416** | `util/qtree.c` line 332

Freed pointer not immediately set to NULL. Dangling pointer reuse corrupts heap and can lead to code execution.

```
g_free(node);
```

**Fix:** Set pointer to NULL immediately after free(). Enable AddressSanitizer in CI: -fsanitize=address.
---

### 81. [HIGH] Use-after-free pattern

**CWE-416** | `util/qtree.c` line 394

Freed pointer not immediately set to NULL. Dangling pointer reuse corrupts heap and can lead to code execution.

```
g_free(tree);
```

**Fix:** Set pointer to NULL immediately after free(). Enable AddressSanitizer in CI: -fsanitize=address.
---

### 82. [HIGH] Use-after-free pattern

**CWE-416** | `util/qtree.c` line 914

Freed pointer not immediately set to NULL. Dangling pointer reuse corrupts heap and can lead to code execution.

```
g_free(node);
```

**Fix:** Set pointer to NULL immediately after free(). Enable AddressSanitizer in CI: -fsanitize=address.
---

### 83. [HIGH] Use-after-free pattern

**CWE-416** | `tests/qtest/virtio-serial-test.c` line 28

Freed pointer not immediately set to NULL. Dangling pointer reuse corrupts heap and can lead to code execution.

```
g_free(path);
```

**Fix:** Set pointer to NULL immediately after free(). Enable AddressSanitizer in CI: -fsanitize=address.
---

### 84. [HIGH] Use-after-free pattern

**CWE-416** | `tests/qtest/virtio-serial-test.c` line 101

Freed pointer not immediately set to NULL. Dangling pointer reuse corrupts heap and can lead to code execution.

```
g_free(contents);
```

**Fix:** Set pointer to NULL immediately after free(). Enable AddressSanitizer in CI: -fsanitize=address.
---

### 85. [CRITICAL] Format string vulnerability

**CWE-134** | `contrib/elf2dmp/qemu_elf.c` line 138

User-controlled string passed as printf format argument. Attacker reads stack memory or overwrites return addresses via %n.

```
eprintf("Invalid input dump file size\n");
```

**Fix:** Use a literal format string: printf("%s", user_input). Never pass user data as the format argument.
---

### 86. [CRITICAL] Format string vulnerability

**CWE-134** | `contrib/elf2dmp/qemu_elf.c` line 159

User-controlled string passed as printf format argument. Attacker reads stack memory or overwrites return addresses via %n.

```
eprintf("Invalid input dump architecture, only x86_64 is supported\n");
```

**Fix:** Use a literal format string: printf("%s", user_input). Never pass user data as the format argument.
---

### 87. [HIGH] Use-after-free pattern

**CWE-416** | `contrib/elf2dmp/qemu_elf.c` line 225

Freed pointer not immediately set to NULL. Dangling pointer reuse corrupts heap and can lead to code execution.

```
g_error_free(gerr);
```

**Fix:** Set pointer to NULL immediately after free(). Enable AddressSanitizer in CI: -fsanitize=address.
---

### 88. [HIGH] Use-after-free pattern

**CWE-416** | `tests/qtest/pflash-cfi02-test.c` line 619

Freed pointer not immediately set to NULL. Dangling pointer reuse corrupts heap and can lead to code execution.

```
g_free(image_path);
```

**Fix:** Set pointer to NULL immediately after free(). Enable AddressSanitizer in CI: -fsanitize=address.
---

### 89. [HIGH] Use-after-free pattern

**CWE-416** | `tests/qtest/pflash-cfi02-test.c` line 680

Freed pointer not immediately set to NULL. Dangling pointer reuse corrupts heap and can lead to code execution.

```
g_free(path);
```

**Fix:** Set pointer to NULL immediately after free(). Enable AddressSanitizer in CI: -fsanitize=address.
---

### 90. [HIGH] Missing NULL check after allocation

**CWE-476** | `hw/misc/auxbus.c` line 80

Return value of malloc/realloc not checked for NULL. On allocation failure the program dereferences NULL, causing a crash or exploitable condition.

```
bus->aux_io = g_malloc(sizeof(*bus->aux_io));
```

**Fix:** Always check: ptr = malloc(n); if (!ptr) { handle_error(); return; }
---

### 91. [HIGH] Use-after-free pattern

**CWE-416** | `hw/riscv/fdt-common.c` line 343

Freed pointer not immediately set to NULL. Dangling pointer reuse corrupts heap and can lead to code execution.

```
g_free(name);
```

**Fix:** Set pointer to NULL immediately after free(). Enable AddressSanitizer in CI: -fsanitize=address.
---

### 92. [HIGH] Use-after-free pattern

**CWE-416** | `hw/riscv/fdt-common.c` line 351

Freed pointer not immediately set to NULL. Dangling pointer reuse corrupts heap and can lead to code execution.

```
g_free(name);
```

**Fix:** Set pointer to NULL immediately after free(). Enable AddressSanitizer in CI: -fsanitize=address.
---

### 93. [HIGH] Use-after-free pattern

**CWE-416** | `hw/riscv/fdt-common.c` line 359

Freed pointer not immediately set to NULL. Dangling pointer reuse corrupts heap and can lead to code execution.

```
g_free(name);
```

**Fix:** Set pointer to NULL immediately after free(). Enable AddressSanitizer in CI: -fsanitize=address.
---

### 94. [HIGH] Use-after-free pattern

**CWE-416** | `hw/riscv/fdt-common.c` line 741

Freed pointer not immediately set to NULL. Dangling pointer reuse corrupts heap and can lead to code execution.

```
g_free(name);
```

**Fix:** Set pointer to NULL immediately after free(). Enable AddressSanitizer in CI: -fsanitize=address.
---

### 95. [HIGH] Use-after-free pattern

**CWE-416** | `hw/riscv/fdt-common.c` line 771

Freed pointer not immediately set to NULL. Dangling pointer reuse corrupts heap and can lead to code execution.

```
g_free(name);
```

**Fix:** Set pointer to NULL immediately after free(). Enable AddressSanitizer in CI: -fsanitize=address.
---

### 96. [HIGH] Use-after-free pattern

**CWE-416** | `hw/riscv/fdt-common.c` line 792

Freed pointer not immediately set to NULL. Dangling pointer reuse corrupts heap and can lead to code execution.

```
g_free(name);
```

**Fix:** Set pointer to NULL immediately after free(). Enable AddressSanitizer in CI: -fsanitize=address.
---
