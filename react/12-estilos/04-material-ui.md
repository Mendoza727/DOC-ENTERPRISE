# 04 - Material UI (MUI)

## Introducción

Material UI (MUI) es la librería de componentes React más popular, basada en Material Design de Google. Ofrece componentes pre-construidos, sistema de theming, y múltiples opciones de personalización. Es ideal para aplicaciones enterprise y dashboards.

---

## Instalación

```bash
# Core + Emotion (motor de estilos por defecto)
npm install @mui/material @emotion/react @emotion/styled

# Iconos
npm install @mui/icons-material

# Date pickers (opcional)
npm install @mui/x-date-pickers dayjs
```

---

## Configuración del Theme

```typescript
// src/theme/theme.ts
import { createTheme } from '@mui/material/styles';

// createTheme personaliza los tokens de diseño de MUI
export const theme = createTheme({
  palette: {
    primary: {
      main: '#2563eb',
      light: '#60a5fa',
      dark: '#1d4ed8',
      contrastText: '#ffffff',
    },
    secondary: {
      main: '#6b7280',
    },
    error: {
      main: '#ef4444',
    },
    background: {
      default: '#f9fafb',
      paper: '#ffffff',
    },
  },
  typography: {
    fontFamily: '"Inter", "Roboto", system-ui, sans-serif',
    h1: { fontSize: '2.5rem', fontWeight: 700 },
    h2: { fontSize: '2rem', fontWeight: 600 },
    h3: { fontSize: '1.5rem', fontWeight: 600 },
    body1: { fontSize: '1rem', lineHeight: 1.6 },
  },
  shape: {
    borderRadius: 8,
  },
  components: {
    // Personalizar componentes globalmente
    MuiButton: {
      styleOverrides: {
        root: {
          textTransform: 'none', // Evitar MAYÚSCULAS
          fontWeight: 600,
        },
      },
      defaultProps: {
        disableElevation: true, // Sin sombra por defecto
      },
    },
    MuiTextField: {
      defaultProps: {
        variant: 'outlined',
        size: 'small',
      },
    },
    MuiCard: {
      styleOverrides: {
        root: {
          boxShadow: '0 2px 8px rgba(0, 0, 0, 0.08)',
        },
      },
    },
  },
});
```

```typescript
// src/main.tsx
import { ThemeProvider, CssBaseline } from '@mui/material';
import { theme } from './theme/theme';

export function App(): JSX.Element {
  return (
    <ThemeProvider theme={theme}>
      {/* CssBaseline normaliza los estilos base */}
      <CssBaseline />
      <Router />
    </ThemeProvider>
  );
}
```

---

## Componentes Básicos

```typescript
import {
  Button,
  TextField,
  Typography,
  Box,
  Stack,
  Card,
  CardContent,
  CardActions,
  Avatar,
  Chip,
  IconButton,
  Tooltip,
} from '@mui/material';
import { Delete, Edit, Add } from '@mui/icons-material';

export function UserCard({ user }: { user: User }): JSX.Element {
  return (
    <Card>
      <CardContent>
        {/* Stack organiza elementos con gap automático */}
        <Stack direction="row" spacing={2} alignItems="center">
          <Avatar src={user.avatar} alt={user.name}>
            {user.name.charAt(0)}
          </Avatar>

          <Box flex={1}>
            <Typography variant="h6">{user.name}</Typography>
            <Typography variant="body2" color="text.secondary">
              {user.email}
            </Typography>
          </Box>

          <Chip
            label={user.role}
            color={user.role === 'admin' ? 'primary' : 'default'}
            size="small"
          />
        </Stack>
      </CardContent>

      <CardActions>
        <Tooltip title="Editar">
          <IconButton color="primary" size="small">
            <Edit />
          </IconButton>
        </Tooltip>
        <Tooltip title="Eliminar">
          <IconButton color="error" size="small">
            <Delete />
          </IconButton>
        </Tooltip>
      </CardActions>
    </Card>
  );
}
```

---

## El prop `sx` - Estilos Inline con Theme

```typescript
// sx permite estilos inline que acceden al theme y soportan responsive
export function Dashboard(): JSX.Element {
  return (
    <Box
      sx={{
        display: 'grid',
        gap: 3, // 3 * 8px = 24px (MUI usa multiplicador de 8px)
        gridTemplateColumns: {
          xs: '1fr',           // mobile: 1 columna
          sm: 'repeat(2, 1fr)', // tablet: 2 columnas
          md: 'repeat(3, 1fr)', // desktop: 3 columnas
        },
        p: 3, // padding: 24px
      }}
    >
      <Card sx={{
        bgcolor: 'primary.main',
        color: 'primary.contrastText',
        '&:hover': {
          bgcolor: 'primary.dark',
          transform: 'translateY(-2px)',
          transition: 'all 0.2s',
        },
      }}>
        <CardContent>
          <Typography variant="h4">1,234</Typography>
          <Typography variant="body2">Usuarios</Typography>
        </CardContent>
      </Card>

      <Card sx={{ bgcolor: 'success.light', color: 'success.contrastText' }}>
        <CardContent>
          <Typography variant="h4">$45,678</Typography>
          <Typography variant="body2">Ventas</Typography>
        </CardContent>
      </Card>
    </Box>
  );
}
```

---

## Formularios con MUI

```typescript
import { TextField, Select, MenuItem, FormControl, InputLabel, Switch, FormControlLabel, Button, Stack } from '@mui/material';
import { useForm, Controller } from 'react-hook-form';

export function UserForm(): JSX.Element {
  const { control, handleSubmit, formState: { errors } } = useForm({
    defaultValues: {
      name: '',
      email: '',
      role: 'user',
      active: true,
    },
  });

  return (
    <form onSubmit={handleSubmit(console.log)}>
      <Stack spacing={3}>
        <Controller
          name="name"
          control={control}
          rules={{ required: 'Nombre obligatorio' }}
          render={({ field, fieldState }) => (
            <TextField
              {...field}
              label="Nombre"
              error={!!fieldState.error}
              helperText={fieldState.error?.message}
              fullWidth
            />
          )}
        />

        <Controller
          name="email"
          control={control}
          rules={{ required: 'Email obligatorio' }}
          render={({ field, fieldState }) => (
            <TextField
              {...field}
              label="Email"
              type="email"
              error={!!fieldState.error}
              helperText={fieldState.error?.message}
              fullWidth
            />
          )}
        />

        <Controller
          name="role"
          control={control}
          render={({ field }) => (
            <FormControl fullWidth>
              <InputLabel>Rol</InputLabel>
              <Select {...field} label="Rol">
                <MenuItem value="user">Usuario</MenuItem>
                <MenuItem value="admin">Admin</MenuItem>
                <MenuItem value="editor">Editor</MenuItem>
              </Select>
            </FormControl>
          )}
        />

        <Controller
          name="active"
          control={control}
          render={({ field }) => (
            <FormControlLabel
              control={<Switch checked={field.value} onChange={field.onChange} />}
              label="Usuario activo"
            />
          )}
        />

        <Button type="submit" variant="contained" size="large">
          Guardar
        </Button>
      </Stack>
    </form>
  );
}
```

---

## Tabla de Componentes Más Usados

| Componente | Propósito | Props clave |
|-----------|-----------|-------------|
| `Button` | Botones | variant, color, size, startIcon |
| `TextField` | Inputs de texto | variant, label, error, helperText |
| `Select` | Selector | value, onChange, label |
| `Card` | Contenedor visual | elevation, sx |
| `Typography` | Texto tipográfico | variant, color, component |
| `Box` | Contenedor genérico | sx (estilos) |
| `Stack` | Layout con gap | direction, spacing, alignItems |
| `Grid` | Grid responsive | container, item, xs, md |
| `Dialog` | Modal/diálogo | open, onClose, maxWidth |
| `AppBar` | Barra de navegación | position, color |
| `Drawer` | Sidebar/cajón | open, onClose, variant |
| `Table` | Tablas de datos | - |
| `Snackbar` | Notificaciones | open, autoHideDuration |
| `Tabs` | Pestañas | value, onChange |

---

## Ejercicios Propuestos

1. **Básico:** Crea una página de perfil con Card, Avatar, Typography y Chip
2. **Intermedio:** Implementa un formulario completo con React Hook Form + Controller + MUI
3. **Avanzado:** Crea un dashboard con layout (AppBar + Drawer + Grid) y dark mode toggle
4. **Experto:** Personaliza el theme completo y crea componentes wrapper reutilizables

## Checklist

- [ ] Configurar ThemeProvider con tema personalizado
- [ ] Usar componentes básicos (Button, TextField, Card)
- [ ] Dominar el prop sx para estilos responsive
- [ ] Integrar con React Hook Form usando Controller
- [ ] Personalizar componentes globalmente en el theme
- [ ] Implementar dark mode con tema dinámico
- [ ] Usar Grid y Stack para layouts

## FAQ

**¿Material UI es pesado?**
Sí, el bundle es grande (~80-100KB gzipped para una app típica). Usa tree-shaking con imports específicos: `import Button from '@mui/material/Button'`.

**¿MUI funciona con Server Components?**
Parcialmente. MUI requiere Emotion (CSS-in-JS), que necesita Client Components. Hay trabajo en progreso para soporte de RSC.

## Enlaces

- [Material UI Docs](https://mui.com/)
- [MUI Component API](https://mui.com/material-ui/api/)

---
> Siguiente: [05 - shadcn/ui](./05-shadcn-ui.md)
