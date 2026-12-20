.PHONY: default help
help:
	@fgrep -h "##" $(MAKEFILE_LIST) | fgrep -v fgrep | sed -e 's/\\$$//' | sed -e 's/##//'

.PHONY: restart-pod
restart-pod:
	@if [ -z "$(POD_NAME)" ] || [ -z "$(NAMESPACE)" ]; then \
		echo "Error: POD_NAME and NAMESPACE are required"; \
		exit 1; \
	fi
	@kubectl get ns "$(NAMESPACE)" >/dev/null || { echo "Error: Namespace '$(NAMESPACE)' not found"; exit 1; }
	@for pod in $$(echo "$(POD_NAME)" | tr ',' '\n'); do \
		pod=$$(echo "$$pod" | xargs); \
		if [ "$$pod" = "$(NAMESPACE)" ]; then \
			echo "Error: POD_NAME '$$pod' and NAMESPACE must not be the same value"; \
			exit 1; \
		fi; \
		if ! kubectl get pod "$$pod" -n "$(NAMESPACE)" >/dev/null 2>&1; then \
			echo "Error: Pod '$$pod' not found in namespace '$(NAMESPACE)'"; \
			exit 1; \
		fi; \
		echo "Deleting pod '$$pod' in namespace '$(NAMESPACE)'..."; \
		kubectl delete pod "$$pod" -n "$(NAMESPACE)"; \
	done
