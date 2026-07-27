# 07 - Chakra UI

## Explicacion Teorica

**Chakra UI** es una libreria de componentes accesibles y altamente personalizable para React. Utiliza un sistema de diseño basado en props (style props) que permite escribir estilos directamente en los componentes sin CSS separado.

## Cuando Utilizarlo

- Proyectos que necesitan accesibilidad out-of-the-box
- Prototipado rapido con buen diseño
- Equipos que prefieren style props sobre clases CSS
- Aplicaciones con requisitos de dark mode

## Cuando NO Utilizarlo

- Proyectos que ya usan Tailwind extensivamente
- Cuando necesitas control total del bundle (Chakra agrega peso)
- Proyectos con design system muy custom que difiere mucho de Chakra
- Next.js App Router con Server Components (limitaciones con RSC)

## Instalacion

```bash
# Next.js con Chakra UI
pnpm add @chakra-ui/react @chakra-ui/next-js @emotion/react @emotion/styled framer-motion
```

```tsx
// app/providers.tsx (Next.js App Router)
'use client';
import { ChakraProvider, extendTheme } from '@chakra-ui/react';

const theme = extendTheme({
  colors: {
    brand: {
      50: '#eff6ff',
      500: '#3b82f6',
      600: '#2563eb',
      700: '#1d4ed8',
    },
  },
  fonts: {
    heading: 'Inter, sans-serif',
    body: 'Inter, sans-serif',
  },
});

export function Providers({ children }: { children: React.ReactNode }) {
  return <ChakraProvider theme={theme}>{children}</ChakraProvider>;
}
```

## Componentes Basicos

```tsx
import {
  Box, Flex, Grid, Text, Heading, Button, Input,
  Card, CardBody, CardHeader, Stack, Badge, Avatar,
  useColorMode, useDisclosure
} from '@chakra-ui/react';

// Layout con style props
function Dashboard() {
  return (
    <Flex direction={{ base: 'column', md: 'row' }} minH="100vh">
      {/* Sidebar */}
      <Box
        w={{ base: 'full', md: '250px' }}
        bg="gray.900"
        color="white"
        p={4}
      >
        <Heading size="md" mb={6}>Admin</Heading>
        <Stack spacing={2}>
          <NavItem>Dashboard</NavItem>
          <NavItem>Users</NavItem>
          <NavItem>Settings</NavItem>
        </Stack>
      </Box>

      {/* Main */}
      <Box flex={1} p={{ base: 4, md: 8 }} bg="gray.50">
        <Grid
          templateColumns={{ base: '1fr', md: 'repeat(3, 1fr)' }}
          gap={6}
        >
          <StatCard title="Users" value="1,234" />
          <StatCard title="Revenue" value="$12,345" />
          <StatCard title="Orders" value="567" />
        </Grid>
      </Box>
    </Flex>
  );
}

// Card component
function StatCard({ title, value }: { title: string; value: string }) {
  return (
    <Card>
      <CardBody>
        <Text fontSize="sm" color="gray.500">{title}</Text>
        <Heading size="lg" mt={2}>{value}</Heading>
      </CardBody>
    </Card>
  );
}
```

## Responsive con Chakra

```tsx
// Responsive via object syntax (no media queries manuales)
<Box
  w={{ base: '100%', sm: '80%', md: '60%', lg: '40%' }}
  p={{ base: 4, md: 8 }}
  fontSize={{ base: 'sm', md: 'md', lg: 'lg' }}
  display={{ base: 'none', md: 'block' }}  // Ocultar en mobile
>
  Contenido responsive
</Box>

// Array syntax (mobile, tablet, desktop)
<Text fontSize={['sm', 'md', 'lg', 'xl']}>Responsive text</Text>
```

## Dark Mode

```tsx
import { useColorMode, useColorModeValue, IconButton } from '@chakra-ui/react';
import { MoonIcon, SunIcon } from '@chakra-ui/icons';

function ThemeToggle() {
  const { colorMode, toggleColorMode } = useColorMode();

  return (
    <IconButton
      aria-label="Toggle theme"
      icon={colorMode === 'dark' ? <SunIcon /> : <MoonIcon />}
      onClick={toggleColorMode}
    />
  );
}

// Valores que cambian con el tema
function Card({ children }) {
  const bg = useColorModeValue('white', 'gray.800');
  const borderColor = useColorModeValue('gray.200', 'gray.700');

  return (
    <Box bg={bg} borderWidth="1px" borderColor={borderColor} rounded="lg" p={6}>
      {children}
    </Box>
  );
}
```

## Formularios

```tsx
import {
  FormControl, FormLabel, FormErrorMessage, Input, Button,
  VStack, useToast
} from '@chakra-ui/react';
import { useForm } from 'react-hook-form';

function LoginForm() {
  const { register, handleSubmit, formState: { errors, isSubmitting } } = useForm();
  const toast = useToast();

  const onSubmit = async (data) => {
    await login(data);
    toast({
      title: 'Login exitoso',
      status: 'success',
      duration: 3000,
    });
  };

  return (
    <form onSubmit={handleSubmit(onSubmit)}>
      <VStack spacing={4}>
        <FormControl isInvalid={!!errors.email}>
          <FormLabel>Email</FormLabel>
          <Input
            type="email"
            {...register('email', { required: 'Email requerido' })}
          />
          <FormErrorMessage>{errors.email?.message}</FormErrorMessage>
        </FormControl>

        <FormControl isInvalid={!!errors.password}>
          <FormLabel>Password</FormLabel>
          <Input
            type="password"
            {...register('password', { required: 'Password requerido' })}
          />
          <FormErrorMessage>{errors.password?.message}</FormErrorMessage>
        </FormControl>

        <Button type="submit" colorScheme="blue" w="full" isLoading={isSubmitting}>
          Iniciar Sesion
        </Button>
      </VStack>
    </form>
  );
}
```

## Comparativa con Otras Librerias

| Aspecto | Chakra UI | Material UI | Shadcn/ui | Tailwind |
|---------|-----------|-------------|-----------|----------|
| Approach | Style props | Styled components | Copy-paste + Tailwind | Utility classes |
| Bundle size | Medio (~40KB) | Grande (~80KB) | Minimal (solo lo que usas) | ~10KB |
| Accesibilidad | Excelente | Buena | Buena (Radix) | Manual |
| Customizacion | Theme tokens | Theme + sx | Full control | Full control |
| Server Components | Limitado | Limitado | Excelente | Excelente |
| Dark mode | Built-in | Built-in | Built-in | Manual |
| Learning curve | Baja | Media | Baja | Baja |

## Ventajas

- Accesibilidad incluida (WAI-ARIA)
- Dark mode sin configuracion extra
- API intuitiva con style props
- Excelente documentacion
- Componentes composables

## Desventajas

- Bundle size considerable
- Limitado con React Server Components
- Depende de Emotion (CSS-in-JS runtime)
- Menor flexibilidad que Tailwind para designs muy custom
- Comunidad mas pequeña que Material UI

## Buenas Practicas

1. **Extender el theme** para colores de marca en vez de hardcodear
2. **Usar useColorModeValue** para todos los colores que cambian con dark mode
3. **Componentes composables** - Usar Stack, Flex, Grid para layout
4. **No mezclar con CSS externo** - Usar solo style props de Chakra
5. **Crear componentes wrapper** para patrones repetidos de tu app

## Checklist

- [ ] Theme extendido con colores de marca
- [ ] Dark mode funcional
- [ ] Formularios con FormControl + validacion
- [ ] Toast para feedback de acciones
- [ ] Responsive con object syntax
- [ ] Modal/Drawer con useDisclosure

## Links Oficiales

- [Chakra UI Docs](https://chakra-ui.com/docs/getting-started)
- [Chakra UI + Next.js](https://chakra-ui.com/getting-started/nextjs-app-guide)
- [Theme Customization](https://chakra-ui.com/docs/styled-system/customize-theme)
