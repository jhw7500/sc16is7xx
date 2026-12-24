# sc16is7xx 작업 지침

SC16IS752 SPI UART용 외부 커널 모듈(`sc16is7xx_ext.ko`). 대상은 i.MX8MP, Linux 5.10.35. 사용법은 `README.md`.

## 빌드
- `.env.example`을 `.env`로 복사해 채운 뒤 `./make-for-imx8`을 실행한다. `.env`와 PC의 경로는 커밋하지 않는다.
- CI는 컴파일하지 않는다. 커밋 전에 로컬 크로스 빌드로 확인한다.

## 배포
- `.ko`를 제품 패키지에 넣는 일은 사용자가 요청할 때만 한다. 먼저 pim-package-jhw의 `docs/sc16is7xx/build-deploy.md`를 읽는다.
- 넣을 때는 깨끗한 소스에서 새로 빌드하고 소스 커밋, SHA-256, Build ID, vermagic, 보드 확인 결과를 함께 기록한다.
- push는 요청받았을 때만 한다.

## 드라이버 주의
- `uart_ops`의 `start_tx`, `stop_tx`, `stop_rx`, `set_mctrl`, `get_mctrl`은 `port->lock`을 쥔 채 불린다. SPI regmap은 잠들 수 있으므로 이 안에서 직접 부르지 않고 kworker로 넘긴다.
- `regcache_cache_bypass`는 레지스터 전체에 걸린다. `efr_lock` 밖의 레지스터 쓰기와 겹치지 않는지 확인한다. 지금 코드에도 `efr_lock` 밖에서 bypass를 켜는 곳이 있다.
- 커널에 내장된 `sc16is7xx`가 따로 있다. device tree의 `compatible`이 `cantops,sc16is752-ext`(또는 `_ext`)여야 이 모듈이 붙고, `nxp,sc16is752`에는 붙지 않는다.
- 통신 속도는 device tree가 주는 클럭(`clocks` 또는 `clock-frequency`)으로 정해진다. `README.md`의 속도 표는 14.7456 MHz 기준이므로, 속도를 말하기 전에 실제 보드의 값부터 확인한다.

## 장비
- 시험 중인 보드는 건드리지 않는다. 보드를 쓰기 전에 점유를 확인한다.
