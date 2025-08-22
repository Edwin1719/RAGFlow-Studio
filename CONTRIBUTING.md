# 🤝 Guía de Contribución

¡Gracias por tu interés en contribuir al proyecto RAG Multimodal! Tu participación es fundamental para mejorar y expandir las capacidades del sistema.

## 📋 Tabla de Contenidos

- [Código de Conducta](#código-de-conducta)
- [Cómo Contribuir](#cómo-contribuir)
- [Configuración del Entorno](#configuración-del-entorno)
- [Tipos de Contribuciones](#tipos-de-contribuciones)
- [Proceso de Desarrollo](#proceso-de-desarrollo)
- [Estándares de Código](#estándares-de-código)
- [Testing](#testing)
- [Documentación](#documentación)
- [Proceso de Review](#proceso-de-review)

## 📜 Código de Conducta

Este proyecto adhiere al Contributor Covenant. Al participar, se espera que mantengas estos estándares:

- Usa un lenguaje inclusivo y respetuoso
- Respeta diferentes puntos de vista y experiencias
- Acepta críticas constructivas
- Enfócate en lo que es mejor para la comunidad
- Muestra empatía hacia otros miembros de la comunidad

## 🚀 Cómo Contribuir

### 1. Fork del Repositorio
```bash
# Crear fork en GitHub y clonar
git clone https://github.com/tu-usuario/RAG_CHATBOT.git
cd RAG_CHATBOT

# Agregar upstream
git remote add upstream https://github.com/Edwin1719/RAG_CHATBOT.git
```

### 2. Crear Rama de Feature
```bash
# Actualizar main
git checkout main
git pull upstream main

# Crear nueva rama
git checkout -b feature/descripcion-breve
# o
git checkout -b fix/descripcion-del-bug
```

### 3. Realizar Cambios
- Implementa tus cambios siguiendo los estándares del proyecto
- Escribe tests apropiados
- Actualiza documentación si es necesario
- Commit con mensajes descriptivos

### 4. Push y Pull Request
```bash
# Push a tu fork
git push origin feature/descripcion-breve

# Crear PR en GitHub
```

## 🛠️ Configuración del Entorno

### Requisitos
- Python 3.8+
- Git
- Cuenta de OpenAI con API key

### Setup Local
```bash
# Clonar repositorio
git clone https://github.com/Edwin1719/RAG_CHATBOT.git
cd RAG_CHATBOT

# Crear entorno virtual
python -m venv RAG
source RAG/bin/activate  # Linux/Mac
# RAG\Scripts\activate     # Windows

# Instalar dependencias
pip install -r requirements.txt

# Configurar variables de entorno
cp .env.example .env
# Editar .env con tus API keys
```

### Verificar Instalación
```bash
# Test básico
python -c "import streamlit; print('Streamlit OK')"
python -c "import docling; print('Docling OK')"
python -c "import openai; print('OpenAI OK')"

# Ejecutar versión básica
streamlit run app.py
```

## 🎯 Tipos de Contribuciones

### 🐛 Bug Reports
**Usar template de issue "Bug Report"**
- Descripción clara del problema
- Pasos para reproducir
- Comportamiento esperado vs actual
- Screenshots si aplica
- Información del sistema (OS, Python version, etc.)

### ✨ Feature Requests
**Usar template de issue "Feature Request"**
- Descripción del problema que resuelve
- Solución propuesta
- Alternativas consideradas
- Casos de uso específicos

### 🔧 Contribuciones de Código

#### Prioridades Actuales
- [ ] **Testing**: Implementar suite de tests comprehensiva
- [ ] **API REST**: Endpoints para integración empresarial
- [ ] **Docker**: Containerización completa
- [ ] **Performance**: Optimizaciones de memoria y velocidad
- [ ] **Documentación**: Tutoriales y ejemplos

#### Áreas de Mejora
- **Nuevos Formatos**: Soporte para más tipos de archivo
- **Modelos IA**: Integración de nuevos modelos/providers
- **UI/UX**: Mejoras en interfaz de usuario
- **Seguridad**: Hardening y best practices
- **Internacionalización**: Soporte multi-idioma

## 🔄 Proceso de Desarrollo

### Workflow
1. **Issue First**: Crear o comentar en issue existente
2. **Design Discussion**: Discutir approach si es feature major
3. **Implementation**: Desarrollar en rama feature
4. **Testing**: Asegurar que tests pasan
5. **Documentation**: Actualizar docs relevantes
6. **PR Review**: Proceso de code review
7. **Merge**: Integración a main branch

### Convenciones de Commits
```bash
# Tipos de commit
feat: nueva funcionalidad
fix: corrección de bug
docs: cambios en documentación
style: formateo, missing semicolons, etc.
refactor: código que no agrega features ni corrige bugs
test: agregar tests
chore: tareas de mantenimiento

# Ejemplos
git commit -m "feat: add support for XLSX files in RAG_Simple"
git commit -m "fix: resolve ChromaDB persistence issue"
git commit -m "docs: update installation guide for Windows"
```

## 📏 Estándares de Código

### Python Style Guide
- Seguir PEP 8
- Usar type hints donde sea posible
- Docstrings para funciones y clases públicas
- Máximo 100 caracteres por línea

### Estructura de Código
```python
"""
Módulo para procesamiento de documentos.
Descripción detallada del propósito del módulo.
"""

import os
from typing import List, Optional
from pathlib import Path

# Imports de terceros
import streamlit as st
from docling import DocumentConverter

# Imports locales
from .utils import helper_function


class DocumentProcessor:
    """Procesador de documentos con Docling."""
    
    def __init__(self, api_key: str) -> None:
        """
        Inicializa el procesador.
        
        Args:
            api_key: API key de OpenAI
        """
        self.api_key = api_key
        self._setup_converter()
    
    def process_file(self, file_path: Path) -> str:
        """
        Procesa un archivo con Docling.
        
        Args:
            file_path: Ruta al archivo a procesar
            
        Returns:
            Contenido en formato markdown
            
        Raises:
            FileNotFoundError: Si el archivo no existe
        """
        if not file_path.exists():
            raise FileNotFoundError(f"Archivo no encontrado: {file_path}")
        
        # Implementación
        pass
```

### Manejo de Errores
```python
# Bueno: Específico y informativo
try:
    result = self.converter.convert(file_path)
except DocumentConversionError as e:
    logger.error(f"Error converting {file_path}: {e}")
    raise ProcessingError(f"Failed to process {file_path.name}") from e

# Evitar: Catching genérico
try:
    result = self.converter.convert(file_path)
except Exception:
    pass  # ❌ No hacer esto
```

## 🧪 Testing

### Estructura de Tests
```
tests/
├── unit/
│   ├── test_document_processor.py
│   ├── test_rag_system.py
│   └── test_utils.py
├── integration/
│   ├── test_docling_integration.py
│   └── test_openai_integration.py
├── fixtures/
│   ├── sample.pdf
│   └── sample.docx
└── conftest.py
```

### Escribir Tests
```python
import pytest
from unittest.mock import Mock, patch
from pathlib import Path

from rag_system import DocumentProcessor


class TestDocumentProcessor:
    """Tests para DocumentProcessor."""
    
    @pytest.fixture
    def processor(self):
        """Fixture para processor instance."""
        return DocumentProcessor(api_key="test-key")
    
    @pytest.fixture
    def sample_pdf(self):
        """Fixture para archivo PDF de prueba."""
        return Path("tests/fixtures/sample.pdf")
    
    def test_process_file_success(self, processor, sample_pdf):
        """Test procesamiento exitoso."""
        with patch.object(processor.converter, 'convert') as mock_convert:
            mock_convert.return_value.document.export_to_markdown.return_value = "# Test"
            
            result = processor.process_file(sample_pdf)
            
            assert result == "# Test"
            mock_convert.assert_called_once_with(sample_pdf)
    
    def test_process_file_not_found(self, processor):
        """Test archivo no encontrado."""
        with pytest.raises(FileNotFoundError):
            processor.process_file(Path("nonexistent.pdf"))
```

### Ejecutar Tests
```bash
# Instalar dependencias de test
pip install pytest pytest-cov pytest-mock

# Ejecutar todos los tests
pytest

# Con coverage
pytest --cov=. --cov-report=html

# Tests específicos
pytest tests/unit/test_document_processor.py::TestDocumentProcessor::test_process_file_success
```

## 📚 Documentación

### Tipos de Documentación

#### Código
- Docstrings para todas las funciones públicas
- Type hints
- Comentarios para lógica compleja

#### Usuario
- README actualizado
- Ejemplos de uso
- Troubleshooting guide

#### Desarrollador
- Documentación de arquitectura
- Guías de setup
- API reference

### Formato
- Usar Markdown para documentos
- Seguir Google Style para docstrings
- Incluir ejemplos de código
- Screenshots para UI changes

## 🔍 Proceso de Review

### Checklist para PRs
- [ ] Tests pasan
- [ ] Código sigue estándares del proyecto
- [ ] Documentación actualizada
- [ ] No breaking changes sin justificación
- [ ] Performance impact considerado
- [ ] Security implications revisadas

### Como Reviewer
- Se constructivo y específico
- Pregunta sobre decisiones de design
- Sugiere mejoras
- Aprueba cuando esté listo

### Como Autor
- Responde a todos los comentarios
- Haz cambios solicitados
- Ping reviewers cuando esté listo
- Se paciente con el proceso

## 🏷️ Release Process

### Versionado
Seguimos [Semantic Versioning](https://semver.org/):
- **MAJOR**: Breaking changes
- **MINOR**: New features (backward compatible)
- **PATCH**: Bug fixes

### Proceso
1. Update CHANGELOG.md
2. Update version en setup.py
3. Create release tag
4. Deploy to production (if applicable)

## 🆘 Necesitas Ayuda?

### Canales de Comunicación
- **Issues**: Para bugs y feature requests
- **Discussions**: Para preguntas generales
- **Email**: egqa1975@gmail.com para temas urgentes

### Recursos
- [Docling Documentation](https://github.com/DS4SD/docling)
- [LangChain Docs](https://python.langchain.com/)
- [Streamlit Docs](https://docs.streamlit.io/)
- [OpenAI API Docs](https://platform.openai.com/docs)

---

## 🙏 Reconocimientos

Agradecemos a todos los contribuidores que han ayudado a mejorar este proyecto:

- Reportando bugs
- Sugiriendo features
- Mejorando documentación
- Contribuyendo código
- Compartiendo el proyecto

¡Tu contribución, sin importar el tamaño, es valiosa para la comunidad!

---

**Happy Coding!** 🚀

*Para más información, contacta a Edwin Quintero Alzate - egqa1975@gmail.com*